

# Extending Open-Automator Modules

## 📋 Index

1. [Module structure](#module-structure)  
2. [Required components](#required-components)  
3. [Development patterns](#development-patterns)  
4. [Data Propagation](#data-propagation)  
5. [Placeholder support](#placeholder-support)  
6. [Practical examples](#practical-examples)  

***

## 🏗️ Module structure <a name="module-structure"></a>

Every Open-Automator module follows this standard structure. 

```python
"""
Open-Automator <ModuleName> Module
Description of features
Support for wallet, WALLET{key}, ENV{var} and VAULT{key} placeholders
"""

# Required imports
import oacommon
import inspect
import logging
from loggerconfig import AutomatorLogger

# Logger for the module
logger = AutomatorLogger.getlogger("oa-modulename")

# Global dictionary for data sharing between tasks
gdict = {}

# Lambda to get the current function name
myself = lambda: inspect.stack()[3]

def setgdict(self, gdictparam):
    """Set the global dictionary"""
    global gdict
    gdict = gdictparam
    self.gdict = gdictparam
```

***

## ✅ Required components <a name="required-components"></a>

### 1. Decorator `@oacommon.trace`

Every task function must have this decorator. 

```python
@oacommon.trace
def my_function(self, param):
    # code...
```

### 2. Standard function structure

```python
@oacommon.trace
def my_function(self, param):
    """
    Description of the function

    Args:
        param (dict) with:
            - parameter1: description - supports WALLET{key}, ENV{var}
            - parameter2: optional description
            - input: optional data from previous task
            - workflowcontext: optional workflow context
            - taskid: optional unique task id
            - taskstore: optional TaskResultStore instance

    Returns:
        tuple (success, outputdata)
    """
    # 1. Initialization
    funcname = myself()
    logger.info(f"{funcname} - Starting execution")

    taskid = param.get("taskid")
    taskstore = param.get("taskstore")
    tasksuccess = True
    errormsg = ""
    outputdata = None

    # 2. List of required parameters
    requiredparams = ["parameter1", "parameter2"]

    try:
        # 3. Parameter validation
        if not oacommon.checkandloadparam(self, myself, requiredparams, param=param):
            raise ValueError(f"Missing required parameters for {funcname}")

        # 4. Retrieve wallet for placeholders
        wallet = gdict.get("wallet")

        # 5. Extract parameters with placeholder support
        param1 = oacommon.getparam(param, "parameter1", wallet) or gdict.get("parameter1")
        param2 = oacommon.getparam(param, "parameter2", wallet) or gdict.get("parameter2")

        # 6. Main logic
        # ... your code here ...

        # 7. Output data for propagation
        outputdata = {
            "result": "value",
            "status": "completed"
        }

    except Exception as e:
        tasksuccess = False
        errormsg = str(e)
        logger.error(f"{funcname} failed: {e}", exc_info=True)

    finally:
        # 8. Store result in task store
        if taskstore and taskid:
            taskstore.setresult(taskid, tasksuccess, errormsg)

    # 9. Required return
    return tasksuccess, outputdata
```

***

## 🔄 Data Propagation <a name="data-propagation"></a>

**Data propagation** allows tasks to automatically pass data to the next task. 

### Standard pattern for receiving input

```python
# If a parameter is not specified, try to use the input from the previous task
if "myparameter" not in param and "input" in param:
    previnput = param.get("input")

    if isinstance(previnput, dict):
        # Look for specific fields
        if "myparameter" in previnput:
            param["myparameter"] = previnput["myparameter"]

        logger.info("Using myparameter from previous task")

    elif isinstance(previnput, str):
        # If it is a string, use it directly
        param["myparameter"] = previnput
```

### Practical examples

**Example 1: Propagate a file path**

```python
# Task 1: Read a file
if "filename" not in param and "input" in param:
    previnput = param.get("input")
    if isinstance(previnput, dict):
        if "filepath" in previnput:
            param["filename"] = previnput["filepath"]
        elif "dstpath" in previnput:
            param["filename"] = previnput["dstpath"]
```

**Example 2: Propagate JSON data**

```python
# Task 2: Send data via HTTP
if "data" not in param and "input" in param:
    previnput = param.get("input")
    if isinstance(previnput, dict):
        if "json" in previnput:
            param["data"] = previnput["json"]
        else:
            param["data"] = previnput
```

***

## 🔐 Placeholder support <a name="placeholder-support"></a>

Placeholders allow using values from: 

- **WALLET{key}** - Secure credentials  
- **ENV{variable}** - Environment variables  
- **VAULT{key}** - Secret vault  

### How to implement support

```python
# 1. Retrieve wallet
wallet = gdict.get("wallet")

# 2. Use oacommon.getparam to resolve placeholders
value = oacommon.getparam(param, "key", wallet) or gdict.get("key")

# 3. For dicts with multiple values
headers = {}
headersparam = param.get("headers", {})
if isinstance(headersparam, dict):
    for key, value in headersparam.items():
        if isinstance(value, str):
            # Resolve placeholder in the value
            headers[key] = oacommon.getparam(f"{key}={value}", key, wallet) or value
        else:
            headers[key] = value
```

### YAML example

```yaml
- name: api_call
  module: oa-network
  function: httpsget
  host: "api.example.com"
  port: 443
  get: "/api/data"
  headers:
    Authorization: "Bearer WALLET{api_token}"
    X-Api-Key: "ENV{MY_API_KEY}"
```

***

## 💡 Practical examples <a name="practical-examples"></a>

### Example 1: Add HTTP PUT to oa-network

See file: `network_extension_httpput.py`. 

**Usage workflow YAML:**

```yaml
---
name: UpdateResourceWorkflow
description: Update a resource via HTTP PUT

tasks:
  - name: prepare_data
    module: oa-utility
    function: setvar
    varname: "resource_data"
    varvalue:
      name: "test"
      value: 123
    on_success: update_resource

  - name: update_resource
    module: oa-network
    function: httpput
    host: "api.example.com"
    port: 8080
    path: "/api/resources/1"
    headers:
      Authorization: "Bearer WALLET{api_token}"
    # 'data' is automatically taken from the previous task input
    on_success: check_result

  - name: check_result
    module: oa-utility
    function: printvar
    on_success: END
```

### Example 2: New Docker module

See file: `oa-docker.py`. 

**Usage workflow YAML:**

```yaml
---
name: DockerNginxWorkflow
description: Start an Nginx container and fetch logs

tasks:
  - name: start_nginx
    module: oa-docker
    function: container_run
    image: "nginx:latest"
    name: "my-nginx"
    ports:
      "8080": "80"
    env:
      NGINX_HOST: "localhost"
      NGINX_PORT: "80"
    detach: true
    on_success: wait
    on_failure: error

  - name: wait
    module: oa-utility
    function: sleep
    seconds: 5
    on_success: get_logs

  - name: get_logs
    module: oa-docker
    function: container_logs
    # 'container' is automatically taken from 'start_nginx'
    tail: 100
    timestamps: true
    on_success: stop_container

  - name: stop_container
    module: oa-docker
    function: container_stop
    # 'container' is automatically propagated
    timeout: 10
    on_success: END

  - name: error
    module: oa-utility
    function: printvar
    on_success: END
```

### Example 3: Extending oa-utility with a new function

```python
@oacommon.trace
def jsonvalidate(self, param):
    """
    Validate JSON against a JSON Schema

    Args:
        param (dict) with:
            - json JSON to validate (can use input)
            - schema: JSON Schema for validation
            - strict: optional strict validation (default: True)
            - input: optional data from previous task

    Returns:
        tuple (success, validation_result)
    """
    import jsonschema
    from jsonschema import validate

    funcname = myself()
    logger.info("Validating JSON data")

    taskid = param.get("taskid")
    taskstore = param.get("taskstore")
    tasksuccess = True
    errormsg = ""
    outputdata = None

    try:
        wallet = gdict.get("wallet")

        # Data propagation
        jsondata = None
        if "jsondata" in param:
            jsondata = param["jsondata"]
        elif "input" in param:
            previnput = param.get("input")
            if isinstance(previnput, dict):
                if "json" in previnput:
                    jsondata = previnput["json"]
                else:
                    jsondata = previnput
            logger.info("Using JSON from previous task")

        if jsondata is None:
            raise ValueError("No JSON data to validate")

        schema = param.get("schema")
        if not schema:
            raise ValueError("JSON Schema is required")

        strict = param.get("strict", True)

        # Validate JSON
        try:
            validate(instance=jsondata, schema=schema)
            validation_passed = True
            validation_errors = []
            logger.info("JSON validation passed")

        except jsonschema.exceptions.ValidationError as e:
            validation_passed = False
            validation_errors = [str(e)]
            logger.warning(f"JSON validation failed: {e}")

            if strict:
                tasksuccess = False
                errormsg = f"JSON validation failed: {e}"

        outputdata = {
            "valid": validation_passed,
            "errors": validation_errors,
            "data": jsondata,
            "strict_mode": strict
        }

    except Exception as e:
        tasksuccess = False
        errormsg = str(e)
        logger.error(f"JSON validation failed: {e}", exc_info=True)

    finally:
        if taskstore and taskid:
            taskstore.setresult(taskid, tasksuccess, errormsg)

    return tasksuccess, outputdata
```

**Workflow YAML:**

```yaml
---
name: ValidateAPIResponse
description: Validate API response against schema

tasks:
  - name: call_api
    module: oa-network
    function: httpget
    host: "api.example.com"
    port: 443
    get: "/api/users/1"
    on_success: validate_response

  - name: validate_response
    module: oa-utility
    function: jsonvalidate
    # jsondata is automatically taken from call_api output
    schema:
      type: "object"
      required: ["id", "name", "email"]
      properties:
        id:
          type: "integer"
        name:
          type: "string"
        email:
          type: "string"
          format: "email"
    strict: true
    on_success: save_result
    on_failure: handle_error

  - name: save_result
    module: oa-io
    function: writefile
    filename: "/tmp/validated_user.json"
    on_success: END

  - name: handle_error
    module: oa-notify
    function: sendtelegramnotify
    tokenid: "WALLET{telegram_bot_token}"
    chatid: ["WALLET{telegram_chat_id}"]
    message: "⚠️ JSON validation failed!"
    on_success: END
```

***

## 📝 Checklist to create a new module

- [ ] Import `oacommon`, `inspect`, `logging`  
- [ ] Configure `logger = AutomatorLogger.getlogger("oa-modulename")`  
- [ ] Define `gdict = {}` and `myself = lambda: inspect.stack()[3]`  
- [ ] Implement `setgdict(self, gdictparam)`  
- [ ] Decorator `@oacommon.trace` on every task function  
- [ ] Complete docstring with parameters and return  
- [ ] Initialize `funcname`, `taskid`, `taskstore`, `tasksuccess`, `errormsg`, `outputdata`  
- [ ] Parameter validation with `checkandloadparam`  
- [ ] Data propagation support from `input`  
- [ ] Placeholder resolution with `getparam` and `wallet`  
- [ ] Error handling with try/except/finally  
- [ ] Appropriate logging (info, debug, warning, error)  
- [ ] Result registration with `taskstore.setresult`  
- [ ] Return `(tasksuccess, outputdata)`  

***

## 🚀 Best practices

1. **Smart logging**: Use appropriate levels. 
   - `INFO`: Main operations  
   - `DEBUG`: Technical details  
   - `WARNING`: Unusual but manageable situations  
   - `ERROR`: Critical errors  

2. **Specific error handling**: Catch specific exceptions before `Exception`.  

```python
except FileNotFoundError as e:
    tasksuccess = False
    errormsg = f"File not found: {str(e)}"
except PermissionError as e:
    tasksuccess = False
    errormsg = f"Permission denied: {str(e)}"
except Exception as e:
    tasksuccess = False
    errormsg = str(e)
```

3. **Flexible data propagation**: Support multiple input formats.  

```python
if "param" not in param and "input" in param:
    previnput = param.get("input")

    # Support dict
    if isinstance(previnput, dict):
        param["param"] = previnput.get("field1") or previnput.get("field2")

    # Support string
    elif isinstance(previnput, str):
        param["param"] = previnput

    # Support list
    elif isinstance(previnput, list) and len(previnput) > 0:
        param["param"] = previnput[0]
```

4. **Structured output**: Always return a dict with useful information.  

```python
outputdata = {
    "status": "success",
    "result": result_value,
    "metadata": {
        "execution_time": elapsed_time,
        "items_processed": count
    }
}
```

***

## 📚 Resources

- Template file: `oa-moduletemplate.py`  
- Existing modules to study:  
  - `oa-network.py` - HTTP/HTTPS requests  
  - `oa-io.py` - File operations  
  - `oa-git.py` - Git operations  
  - `oa-utility.py` - Utility functions  

***
