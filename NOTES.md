    # Install a pip package in the current Jupyter kernel
    '''
    If running this outputs "ERROR: Could not find an activated virtualenv (required)", you'll need to edit your 
    ~/.bashrc file. The line below should be set to false:
    
    export PIP_REQUIRE_VIRTUALENV=false
    '''
    import sys
    !{sys.executable} -m pip install sht-sensor