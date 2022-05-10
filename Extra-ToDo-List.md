In addition to
[the issues on github](https://github.com/tempoCollaboration/OQuPy/issues)
we here list further todos ...

### major
* link with QuTiP objects
* ensure physical density matrices in Pauli basis

### medium
* try GPU computation
* vectorize correlation.correlation()
* make standard controls part of chain control
* make parsing better, with raising exceptions (no assert statements)
* create a control tutorial
* create a parameter tutorial
* make AugmentedMPS for correlated states more accessible

### minor
* pylint: consider-using-f-string
* pylint: other improvements possible
* process tensor with start and end times?
* better error messages for time dependent functions
* bug: Three-State-Model:80cac6c
* add title to progress bars
* make start time in tempo optional
* add AugmentedMPS to API outline
* check API outline links
* add tox to requirements_ci.txt
* make `uitl.create_delta()` computationally more efficient
