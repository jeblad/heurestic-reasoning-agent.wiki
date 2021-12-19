.. role:: bash(code)
   :language: bash

Basic use
=========

This software is for building, running, and managing `software agent <https://en.wikipedia.org/wiki/Software_agent>`_. It does not define the models, it uses a model and its layouts to build an agent. That instance can then be run, stopped, and later run again, and will learn as it goes. There is no explicit training mode or inference mode, there is only an up mode where the instance is either single stepping, running between break points, or running continuously.

:bash:`build` – Building an instance
------------------------------------

An instance is built from family definitions of a model and a layout, using those to create a local json-file, which will then be a quite large. Definition of that file, and thus the instance, can be adjusted through statements in a `.herarc` file in the users home directory or a `hera.json` file in the actual work directory. Most of the file consists of initial weights set to zero. Those will slowly adapt during use, contrary to usual artificial neural networks that does not adapt during normal use.

Wiring of an instance is usually quite difficult to change after it is defined. It might be possible to grow some parts of the instance, but to shrink specific parts can be very difficult and often require retraining of those parts. Refer to the documentation of actual models for what they support of growing and shrinking.

Each model should have an example layout, that should be pretty light on the GPGPU, and it should be sufficient for test purposes. It would not be sufficient for any real work.

Usually, it should be enough to pip-install the repo for a family, or git-clone to the working directory, and then use that to build an instance. Something like

.. code-block:: bash

  hera --family <family> --layout <layout> build

where :bash:`hera` is the command and :bash:`build` is the subcommand for the actual action. The arguments :bash:`<family>` and :bash:`<layout>` should be replaced with the actual names, for example :bash:`abraxas` and :bash:`example`.

.. code-block:: bash

  hera --family abraxas --layout example build

This should build a json-file in the current working directory, but it will not run the newly created instance. Unless it is given an explicit file name, it will have the identifier as file name. A newly built instance will be missing parts of the dynamic state. It is not only comatized, it is dead, as it lacks the dynamic state.

After building an agent, it can be identified either through :bash:`--identifier` or in some cases by :bash:`--callsign` if it is unique in the context. Identifiers of UUID type should be close to unique, while a callsign could have a lot of collisions. An identifier could be partial as long as it uniquely identifies an agent in the given context. In the case of the subcommand :bash:`down` it means that if a single agent is running, then it is not necessary to provide any identifier.

:bash:`up` – Running an instance
--------------------------------

An agent is upped when it is run. The state is loaded into the device, and iterations started. When a newly created instance is upped, it will be copied to a local cache the first time it is stopped or otherwise ordered to make a copy of itself. The copy will be a complete running state, and on next up the iterations will be resumed. Because the agent is continuously evolving when it is running, there is no finite version of the agent. The weights may represent some kind of semistatic state, but the travelling spikes will represent a highly dynamic state. It is possible to copy the file stored in the local cache, but that will only be a copy at a specific time, and on the next up the copy and the original will start to diverge.

It is important to note that a local instance as a json-file may be upped, but when it is stopped the agent is represented by the json-file in the cache. The local json-file in the working directory does not evolve, the version in the cache does.

An upped agent can be run in normal mode, in :bash:`--interactive` mode, or in :bash:`--daemon` mode. In normal mode some initial output will be made, but otherwise no interactions will be provided. If :bash:`--silent` mode is invoked it should be fairly safe to put the agent in the background. In :bash:`--interactive` mode a prompt for interaction is provided. This can be set to start at once, or the prompt may arrive after some number of iterations. The interactive prompt may be closed, and normal mode will be resumed. If a signal is sent to the agent, possible by the keyboard to an agent running in the terminal, the interactive mode will be resumed. The whole python host interface is available from the prompt, but access to the CUDA device might be limited.

In daemon mode the agent detaches from the terminal, and all communications must go through assigned ports.

Either an instance is upped by the filename

.. code-block:: bash

  hera up <filename>

or an agent is upped by the identifier

.. code-block:: bash

  hera --uuid <uuid> up

To both use an identifier (or a callsign) and a filename is an error.

An upped (and thus running) agent can be stopped from the keyboard of a controlling terminal. Typically, this is done by sending a kill signal, usually bound to ctrl-c.

:bash:`down` – Stopping an instance
-----------------------------------

An downed agent does not run, it is in coma. The state is maintained in the json-file in the cache, but it is not any longer maintained at the device. When an upped agent is stopped, the present state in the device is offloaded as the json-file. The present state is a complete representation of the active state, thus the agent can be restarted at a later moment.

Again, the state is preserved by the json-file in the cache, not by the local file in the working directory. The local json-file in the working directory does not evolve, the version in the cache does.

All running agents have a pid-file with the same name as the identifier, and storing the process id. This is used 

:bash:`destroy` – Destroying an instance
----------------------------------------

An agent is destroyed when it is not needed anymore. When an agent is destroyed the managing software tries to verify that it does not run anymore, that is it has no pid-file, and if it can proceed it will remove the json-file from the cache.

The safe way to stop the instance would be to issue a :bash:`down` to the instance before it is destroyed, or to use the keyboard to signal a kill. In some weird cases a pid-file might be removed before an agent is stopped, but in those cases the running process can be terminated with a normal kill command.

This is an action that can not be undone, as there is no other copy of the running instance outside the cache. Even if the instance is retrained with the same data, it might not converge to the same state. Added noise might give another state, and even round off errors might be sufficient to give variations.