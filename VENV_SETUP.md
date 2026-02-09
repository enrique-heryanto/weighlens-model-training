### Setup Virtual Environment for Jupyter Kernel
To set up a virtual environment for your Jupyter notebooks, follow these steps:

1. **Create a Virtual Environment**:
   Open your terminal or command prompt and navigate to your project directory. Run the following command to create a virtual environment named `venv`:
   ```bash
   python -m venv venv
   ```
2. **Activate the Virtual Environment**:
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
3. **Install Required Packages**:
   With the virtual environment activated, install the necessary packages using pip. For example:
   ```bash
   pip install -r requirements.txt
   ```

4. **Register the Virtual Environment as a Jupyter Kernel**:
   Install the `ipykernel` package if it's not already installed:
   ```bash
   pip install ipykernel
   ```
   Then, register your virtual environment as a new kernel:
   ```bash
   python -m ipykernel install --user --name=venv --display-name "Python (venv)"
   ```
5. **Select the Kernel in Jupyter Notebook**:
   - Open Jupyter Notebook or JupyterLab (or restart VSCode with Jupyter extension).
   - When you open a notebook, go to the kernel selection menu and choose "Python (venv)".