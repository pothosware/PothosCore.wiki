================================================
Welcome to the Pothos project
================================================

.. image:: http://www.joshknows.com/images/cache/a88960627c977ee93b544b8e8f24c438.png

================================================
`Features summary`_
================================================

Pothos is a feature-full dataflow programming software suite.

* API to design data flows composed of modular blocks
* Graphical interface to design, deploy, and monitor
* Integration of 3rd party toolkits such as DSP libraries
* Support computational offload to GPUs, DSPs, FPGAs
* Custom processing blocks in any language (we have a binding for)
* Distributing across threadpools, processes, and nodes on a network
* Minimally invasive scheduler, minimal boilerplate for custom blocks

See the `Features summary`_ page for more detailed information.

.. _`Features summary`: https://github.com/pothosware/pothos/wiki/Features

================================================
`Build and install`_
================================================

Pothos can be built and installed on a variety of systems including Windows, OSX, and Linux.
See the `Build Guide`_ for dependencies and compilation instructions.

.. _`Build and install`: https://github.com/pothosware/pothos/wiki/BuildGuide
.. _`Build Guide`: https://github.com/pothosware/pothos/wiki/BuildGuide

.. image:: http://i.imgur.com/n7WReFx.png

Pothos is a relatively new project. No pre-built binaries yet!

================================================
`Documentation`_
================================================

* Use the `Blocks Coding Guide`_ to create custom processing blocks to use within the Pothos Framework.
* Checkout the `Doxygen generated documentation`_ for the Pothos Framework API.
* `Extend serialization support`_ for custom data structures to traverse network boundaries.

.. _`Documentation`: https://github.com/pothosware/pothos-library/wiki/BlocksCodingGuide
.. _`Blocks Coding Guide`: https://github.com/pothosware/pothos-library/wiki/BlocksCodingGuide
.. _`Doxygen generated documentation`: http://pothosware.github.io/pothos/index.html
.. _`Extend serialization support`: https://github.com/pothosware/pothos-library/wiki/ExtendingSerialization

================================================
`Component map`_
================================================

.. _`Component map`: https://github.com/pothosware

+------------------------------------------------+----------------------------------------------------------------------------------------------+
| **Core libraries**                                                                                                                            |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Pothos library`_                              | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/pothos_small.png  |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Serialization`_                               | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/serial_small.png  |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| **GUI support**                                                                                                                               |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Pothos designer GUI`_                         | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/qt_small.png      |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Pothos widgets`_                              |                                                                                              |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| **Processing blocks**                                                                                                                         |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Pothos blocks`_                               |                                                                                              |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `OpenCL support`_                              | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/opencl_small.png  |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| **Language bindings**                                                                                                                         |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Pothos Python bindings`_                      | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/python_small.png  |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Pothos Java bindings`_                        | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/java_small.png    |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| **Support libraries**                                                                                                                         |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Theron concurrency library`_                  | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/theron_small.png  |
+------------------------------------------------+----------------------------------------------------------------------------------------------+
| `Poco development framework`_                  | .. image:: https://raw.githubusercontent.com/wiki/pothosware/pothos/images/poco_small.png    |
+------------------------------------------------+----------------------------------------------------------------------------------------------+

.. _`Pothos library`: https://github.com/pothosware/pothos-library/wiki
.. _`Pothos designer GUI`: https://github.com/pothosware/pothos-gui/wiki
.. _`Pothos widgets`: https://github.com/pothosware/pothos-widgets/wiki
.. _`Pothos blocks`: https://github.com/pothosware/pothos-blocks/wiki
.. _`Pothos Python bindings`: https://github.com/pothosware/pothos-python/wiki
.. _`Pothos Java bindings`: https://github.com/pothosware/pothos-java/wiki
.. _`Serialization`: https://github.com/pothosware/pothos-serialization/blob/master/README.md
.. _`OpenCL support`: https://github.com/pothosware/pothos-opencl/wiki
.. _`Theron concurrency library`: http://www.theron-library.com/
.. _`Poco development framework`: http://pocoproject.org/
