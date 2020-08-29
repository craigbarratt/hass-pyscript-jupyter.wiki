If Jupyter is unable to connect to pyscript in HASS, here are a few debugging suggestions:
* Pyscript version 0.11 does not support Jupyter. You need to be running the master code, or the next release when it comes out (hopefully soon).  To confirm, look in the Services tab in the Developer Tools and confirm you can see a service `pyscript.jupyter_kernel_start`.
* in `kernel.json`, add a `-vvv` argument after `hass_pyscript_kernel.py` to turn on debugging, eg:
```json
{
 "argv": [
  "python",
  "KERNEL_DIRECTORY/pyscript/hass_pyscript_kernel.py",
  "-vvv",
  "{connection_file}"
 ],
 "display_name": "hass pyscript",
 "language": "python"
}
```
* turn on debugging for pyscript, eg in the HASS configuration file:
```yaml
logger:
  logs:
    custom_components.pyscript: debug
```
* Run Jupyter to see if the debug output gives a clue. With Juptyer console, here's an example of the expected debug output:
```
2020-08-28 22:20:21 DEBUG (MainThread) [custom_components.pyscript] service call to jupyter_kernel_start: {'ip': '127.0.0.1', 'key': '2ef959d7-d48314ef7a93ff9557e334f6', 'transport': 'tcp', 'signature_scheme': 'hmac-sha256', 'kernel_name': 'pyscript', 'state_var': 'pyscript.jupyter_ports_f4b39c0745'}
2020-08-28 22:20:21 INFO (MainThread) [custom_components.pyscript.jupyter_kernel] Starting session jupyter_0
2020-08-28 22:20:21 DEBUG (MainThread) [custom_components.pyscript.jupyter_kernel] iopub_listen connected
2020-08-28 22:20:21 DEBUG (MainThread) [custom_components.pyscript.jupyter_kernel] control_listen connected
2020-08-28 22:20:21 DEBUG (MainThread) [custom_components.pyscript.jupyter_kernel] control_listen connected
2020-08-28 22:20:21 DEBUG (MainThread) [custom_components.pyscript.jupyter_kernel] stdin_listen connected
2020-08-28 22:20:21 DEBUG (MainThread) [custom_components.pyscript.jupyter_kernel] shell_listen connected
2020-08-28 22:20:21 DEBUG (MainThread) [custom_components.pyscript.jupyter_kernel] heartbeat_listen connected
```
If you don't see the service call message that means `hass_pyscript_kernel.py` was not successful in making the service call via the httpd request.  With the `-vvv` option you should see output from `hass_pyscript_kernel.py` (where you starter Jupyter) that shows the URL it is attempting and the result. Check the token you set near the top of `hass_pyscript_kernel.py`.