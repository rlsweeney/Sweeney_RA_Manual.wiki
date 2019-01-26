You can call MATLAB from within Jupyter notebooks. Can then embed markdown / latex along side collapsible MATLAB code in a single document. 

I primarily followed [these steps](https://am111.readthedocs.io/en/latest/jmatlab_install.html) when setting this up. My setup is Windows though, so I'll include anything different I did below. 

Note that Jupyter relies on Python, so you need to have that setup first. If you haven't done this, Quantitative Economics has [detailed instructions](https://lectures.quantecon.org/py/getting_started.html).

**Step 1: Install MATLAB Engine for Python**    
From the [MATLAB website](https://www.mathworks.com/help/matlab/matlab_external/install-the-matlab-engine-for-python.html)
```
cd "matlabroot\extern\engines\python"
python setup.py install
```

**Step 2: Install the python matlab kernel**    
From command prompt:
```
pip install matlab_kernel
python -m matlab_kernel install
```
To check install, type: `jupyter kernelspec list`

