## Linux Dynamic Debug
* https://www.be1scrm.com/community/docs/DOC-335495
* https://www.kernel.org/doc/html/v4.11/admin-guide/dynamic-debug-howto.html
* cat /sys/kernel/debug/dynamic_debug/control
* example:
   * $echo 'file ipu_device.c +p' > /sys/kernel/debug/dynamic_debug/control