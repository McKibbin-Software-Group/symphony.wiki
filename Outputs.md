After processing a model that has been expressed in Symphony we must have:

* a complete representation of each equation in the model sufficient to be able to execute those equations as part of solving a G-Cubed model. This representation does not need to be serialised in text (CSV or Python scripts) as happens with `SYM`.

* details of all variables and parameters in the model and the type of each variable in the model. 

* sufficient information to be able to generate and label projections produced by a G-Cubed model. 

* sufficient information to document the model in detail (variables, domains, equations etc). 

* sufficient information to diagnose syntax and logic errors in model specifications.

Given a Symphony model definition, a processor must be able to convert that definition into a Python object model that can be fully interrogated and used to drive live presentation of model documentation and model results.
