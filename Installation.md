# Installation

It is recommended that hominid be installed in a virtual environment as described in [Setting up the Python virtual environment](https://github.com/blekhmanlab/hominid/wiki/Set-up-a-virtualenv-on-Linux).

hominid can be installed in one step using `pip`:

```
(venv_hominid)$ pip install git+https://github.com/blekhmanlab/hominid.git
```

Alternatively hominid can be installed in 'editable' mode. This allows the user to modify the source code. To install hominid this way first clone the repository and then install with `pip -e` as follows:

```
(venv_hominid)$ git clone https://github.com/blekhmanlab/hominid.git
(venv_hominid)$ cd hominid
(venv_hominid)$ pip install -e .
```