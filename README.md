# PySpark Jupyter tutorial
An easy installation of PySpark on Jupyter

## Prerequisites
1. Install Java and JDK 21 and not later. See: [www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html)

Make sure JAVA_HOME is set:
```bash
echo $JAVA_HOME
```

## Setup
1. Check your Python3 Version. (In this example, we assume pythonr version 3.11, but you may adjust to higher version.)
```bash
python3.11 --version
```
2. Open Python venv (optional)
```bash
python3.11 -m venv .venv3.11
source .venv3.11/bin/activate
```
3. Install necessary packages
```bash
pip install jupyter
```
4. Run Jupyter
```bash
jupyter notebook
```
5. Open a notebook
- In the web console that opens, open a new notebook of Python 3
6. Test a demo notebook
- Copy the content of the file [demo.ipynb](https://github.com/ransilberman/pyspark-jupyter-tutorial/blob/main/demo.ipynb)


