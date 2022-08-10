To convert a Jupyter Notebook to a StreamLit application, you can do the following: 

`jupyter nbconvert --to script API_testing.ipynb`
`streamlit run app.py`

However, you may run into some issues.  

### NameError: name 'display' is not defined
It seems like Streamlit does not have the `display` function, so we will need to replace it with something like `print`

### Converting the Jupyter notebook only displays the first step
It appears that when you convert a Jupyter notebook to a Streamlit application, it will only display the first step.  
