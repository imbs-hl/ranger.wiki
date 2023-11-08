## General

### I get strange compilation errors
ranger requires C++14 support. On an up-to-date system with a recent R version, it should compile fine. If it is not working, try these things:
1. Update R to the newest version. 
2. Set "CXX = g++ -std=gnu++14" or similar in your local Makevars file. On Linux and Mac, the file should be `~/.R/Makevars`, see [here](https://cran.r-project.org/doc/manuals/r-devel/R-exts.html#Package-subdirectories) for other locations.
3. Update your C++ compiler 

If all that does not help, please open an issue and report your operating system, R version and (if possible) contents of your Makevars file.

### What happens in case of ties in classification?
One of the tied classes is selected randomly (in terminal nodes and forest aggregation).

### In which order are nodes split?
Splitting starts at the root (nodeID 0) and continues non-recursively by alway splitting the smallest available nodeID. Example: 

````
             0
          /     \
        /         \
       1           2
     /  \        /   \
    3    4      5     6
              /   \  
             7     8
````

### How to avoid memory problems with survival forests?
Consider reducing the number of time points for estimation of the cumulative hazards. This can be done by reducing the number of unique time points in the data, e.g. by rounding. We might add an option to do this automatically in the futures, see [#410](../../issues/410).

## R version

### How to save ranger models on disk?
I recommend to use `saveRDS()`. The ranger forest objects are already serialized.

### How to save memory when calling ranger?
Since version 0.11.5, use the `x`/`y` interface with a matrix for `x`. In older versions, use `dependent.variable.name` and `data`. For GWAS data, use the _GenABEL_ package.

### How are trees saved in ranger?
The trees are saved in `rf$forest$child.nodeIDs`, `rf$forest$split.varIDs` and `rf$forest$split.values`:

`child.nodeIDs` is a list containing two vectors for each tree. These are the child node IDs for each node in the tree. The left children in the first vector, the right children in the second vector. The nodeIDs are 0-indexed. However, since the root of a tree (ID 0) cannot be a child, the 0 is used for terminal nodes. 

In `split.varIDs` there is a vector for each tree with the splitting variables for each node in the tree. These IDs are 0-indexed, too. ~If you use the formula interface, the 0-variable should be the outcome.~ Terminal nodes also have a 0 here. <br />
**Update:** Since version 0.11.5, the outcome is not included in the variable IDs anymore.

In `split.values` the splitting values for all nodes are saved. In terminal nodes, the outcome for this node is saved in `split.values`.

Note: A 0 in `split.varIDs` is no sufficient condition for a terminal node. Check `child.nodeIDs` to be sure. 

**Update:** The `treeInfo()` function is the recommended interface to access trees of ranger objects.

### How to get class votes in classification?
If you want to predict probabilities use `probability = TRUE`, e.g.
````R
ranger(Species ~ ., data = iris, probability = TRUE)
````
If you still want to get the votes out of hard classification, use `predict.all = TRUE` in `predict()`. See [#288](https://github.com/imbs-hl/ranger/issues/288#issuecomment-375628972) for out-of-bag predictions.

### How to calculate a proximity matrix?
Use `edarf::extract_proximity()`. See [#234](https://github.com/imbs-hl/ranger/issues/234#issuecomment-342743113) for out-of-bag predictions.

### How to combine the trees of two ranger objects?
See [#356](https://github.com/imbs-hl/ranger/issues/356#issuecomment-425013209) for a combination function. We will probably add a similar function to the package in the future.
