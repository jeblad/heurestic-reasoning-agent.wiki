Basic use
=========

This software is for building, running, and managing `software agent <https://en.wikipedia.org/wiki/Software_agent>`_. It does not define the models, it uses a model and its layouts to build an agent. That instance can then be run, stopped, and later run again, and will learn as it goes. There is no explicit training mode or inference mode, there is only an up mode where the instance is either single stepping, running between break points, or running continuously.

Building an instance
--------------------

An instance is built from family definitions of a model and a layout, which will then be a quite large json-file. Definition of that file, and thus the instance, can be adjusted through statements in a `.herarc` file in the users home directory or a `hera.json` file in the actual work directory. Most of the file consists of initial weights set to zero. Those will slowly adapt during use, contrary to usual artificial neural networks that do not adapt during normal use.

Wiring of an instance is usually quite difficult to change after it is defined. It might be possible to grow some parts of the instance, but to shrink specific parts can be very difficult and often require retraining of those parts. Refer to the documentation of actual models for what they support of growing and shrinking.

Each model should have an example layout, that should be pretty easy on the GPGPU, and it should be sufficient for test purposes.

Usually, it should be enough to pip-install (or clone) the repo for a family, and then use that to build an instance. Something like

.. code-block:: bash

  hera --family <family> --layout <layout> build

where :code:`hera` is the command and `build` is the subcommand for the actual action. The arguments `<family>` and `<layout>` should be replaced with the actual names, for example `abraxas` and `example`.

.. code-block:: bash

  hera --family abraxas --layout example build

This should build a json-file in the current working directory, but it will not run the newly created instance.

After building an agent, it can be identified either through `--identifier` or in some cases by `--name` if it is unique. Identifiers of UUID type should be close to unique, while a name could have a lot of collisions. An identifier could be partial as long as it uniquely identifies an agent in the given context. In the case of the subcommand `down` it means that if a single agent is running, then it is not necessary to provide any identifier.


Running an instance
-------------------

Stopping an instance
--------------------

Destroying an instance
----------------------