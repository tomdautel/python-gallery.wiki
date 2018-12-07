In this example, I create categorical data that is stored in a Pandas dataframe.  The data (values) are stored in a single column (although the category is stored in a second column).  For instance, here is a sample of the data created:

<img src="https://github.com/tomdautel/python-gallery/blob/master/Img0001.JPG" width="150"> 
<br/> 
<br/> 

Here is the relevant code for creating this data:

```python
# generate empty dataframe, assign data types
df = pd.DataFrame(data=None,columns=['Fuel','MW'])
df = df.astype(dtype={'Fuel':'category', 'MW':'float'})

# create and seed a randomstate object (to make #s repeatable below)
rnd = np.random.RandomState(2)

mymean = 3 # starting mean value for use in the distribution below
mysigma = 0.8 # sigma value for use in the distribution below
myfuels = ['Bio','Coal','Hydro','Gas','Oil','Solar','Wind','Other'] # categories
mysize = 1000 # number of data points per category

# Loop through categories. For each, generate fake data and append to df.
for myfuel in myfuels:
    myMWs = list(rnd.lognormal(mean=mymean,sigma=mysigma,size=mysize)) # random generated data
    # Massage data into a new temporary dataframe, created from a dict based on the data
    newdata = pd.DataFrame({'Fuel': [myfuel]*mysize,
                           'MW':  myMWs})
    
    # Append the temporary dataframe to df
    df = df.append(newdata,
                   ignore_index=True # this prevents the index numbers from duplicating
                  )    
    
    # Increment the value of mymean, to create categorical data with different distributions
    mymean = mymean + 0.4
```

Here is a link to a working Jupyter notebook with this data:

https://github.com/tomdautel/python-gallery/blob/master/CreateSingleColumnCategoricalData.ipynb