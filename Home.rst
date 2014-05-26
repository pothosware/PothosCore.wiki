Warning! Pothos is under heavy development!

**Project goals**

* API to design data flows composed of modular blocks
* Graphical interface to design, deploy, and monitor
* Integration of 3rd party toolkits such as DSP libraries
* Support computational offload to GPUs, DSPs, FPGAs
* Custom processing blocks in any language (we have a binding for)
* Distributing across threadpools, processes, and nodes on a network
* Minimally invasive scheduler, minimal boilerplate for custom blocks

**What works now?**

The core pothos-library has much work to come.
However, its functional enough to allow users to create custom blocks,
connect them into a topology, and execute the design.
A topology can even coordinate blocks distributed across remote nodes.
The best way to see whats going on in development is to take a look at the issue trackers:

* https://github.com/pothosware/pothos-library/issues
* https://github.com/pothosware/pothos-gui/issues
* etc...

+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Pothos library`_                              | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/pothos_small.png  |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Pothos GUI frontend`_                         | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/qt_small.png      |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Serialization`_                               | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/serial_small.png  |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `OpenCL support`_                              | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/opencl_small.png  |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Pothos Python bindings`_                      | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/python_small.png  |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Pothos Java bindings`_                        | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/java_small.png    |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Theron concurrency library`_                  | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/theron_small.png  |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Poco development framework`_                  | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/poco_small.png    |
+------------------------------------------------+----------------------------------------------------------------------------------------------+

.. _`Pothos library`: https://github.com/pothosware/pothos-library/wiki
.. _`Pothos GUI frontend`: https://github.com/pothosware/pothos-gui/wiki
.. _`Pothos Python bindings`: https://github.com/pothosware/pothos-python/wiki
.. _`Pothos Java bindings`: https://github.com/pothosware/pothos-java/wiki
.. _`Serialization`: https://github.com/pothosware/pothos-serialization/blob/master/README.md
.. _`OpenCL support`: https://github.com/pothosware/pothos-opencl/wiki
.. _`Theron concurrency library`: http://www.theron-library.com/
.. _`Poco development framework`: http://pocoproject.org/
