Basic use
=========

This software is for building, running, and managing agents. It does not define the models, it uses a model and its layouts to build an agent. That instance can then be run, stopped, and later run again, and will learn as it goes. There is no explicit training mode or inference mode, there is only an up mode where the instance is either single stepping, running between break points, or running continuously.

Building an instance
--------------------

An instance is built from a model according to a layout, which will then be a quite large json-file. That file, and thus the instance, can be adjusted through statements in a `.herarc` file in the users home directory or a `hera.json` file in the actual work directory.

Wiring of an instance is usually quite difficult to change after it is defined. It might be possible to grow some parts of the instance, but to shrink specific parts can be very difficult and often require retraining of those parts. Refer to the documentation of actual models for what they support of growing and shrinking.

