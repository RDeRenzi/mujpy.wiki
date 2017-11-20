mujpy relies on the following extra modules: numpy, scipy, ipywidgets, iminuit, matplotlib, dill
mujpy is made of the following classes

* [[mugui| The ``mugui`` class]] - a large class, producing the gui through ipywidgets. It provides all external services subdivided in tabs thet are public methods of the class. Private methods of each class construct the service. ``mugui`` has many public attributes, the essential generic parameters that are needed across its methods.
* [[mucomponents| The ``mucomponents`` class]] - a class of elementary MuSR fitting functions, called fit components, for iminuit minimization, characterized by a two letter method name with no leading underscore (_), such as ``ml``,``mg``,``bl` etc. Additional methods named e.g. _chisquare_, _add_, _load_data_, etc. perform ancillary tasks, providing the cost function, the addition of several components, the loading of the experimental data etc.
* [[aux| The ``aux`` module]] -
* [[murs2py| The ``murs2py'' class]] -