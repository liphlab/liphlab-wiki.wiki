# Simple Parallelization in Python

When working with stochastic models, where you need to run multiple simulations either with varying parameters or multiple times, an effective and efficient approach is to use Python in conjunction with bash scripting. This method leverages the power of parallel processing, significantly reducing computation time.

Firstly, create a Python script capable of running a single instance of your simulation. Design this script to accept input parameters using the `sys` library. This setup allows for flexible and dynamic adjustment of simulation parameters at runtime. Your Python script should focus on processing these parameters to run the simulation and then output the results, either to a file or standard output.

Next, write a bash script to automate the running of multiple instances of your Python script. This bash script will iterate over a predefined set of parameters or a range of values, invoking the Python script with each different set of parameters. Here, you can exploit bash's ability to run processes in parallel. By using commands like `&` (to run processes in the background) and `wait` (to synchronize the completion of background processes), you can execute multiple instances of your simulation concurrently. This parallel execution is especially beneficial when dealing with large-scale simulations or when performing extensive parameter sweeps.

Here's a simple example to illustrate this approach:

1. Python Script (simulate.py): Accepts parameters and runs a single simulation.
```python
import sys

# Example function to simulate model
def run_simulation(param):
    # Simulation logic here
    pass

if __name__ == "__main__":
    parameter = sys.argv[1]
    run_simulation(parameter)
```

2. Bash Script (run_simulations.sh): Iterates over parameters, running simulations in parallel.
```bash
#!/bin/bash

# Path to your Python script
PYTHON_SCRIPT="./simulate.py"

# Define the number of cores
NUM_CORES=$(nproc)

# Example parameters for illustration
START=1
END=5
STEP=1

# Use a subshell to prepare the arguments and pipe them to xargs
(
for param in $(seq $START $STEP $END); do
    # Print the arguments for each simulation
    printf "%s %d\n" "$PYTHON_SCRIPT" "$param"
done
) | xargs -I {} -P $NUM_CORES sh -c "python {}"

```

# Parallelization in Python - Numba

Numba is a just-in-time (JIT) compiler for Python that allows for fast execution of Python code by translating it into optimized machine code at runtime. Numba works by analyzing and optimizing the code at the function level, and can automatically parallelize loops and other computations across multiple CPU cores or GPUs. This makes it a powerful tool for accelerating Python code without the need to rewrite it in another language. In this wiki, we will provide an introduction to Numba and explore its various features and capabilities.

 **TO BE DONE**

# Parallelization in Julia

Julia has built-in support for parallel programming, making it easy to parallelize code and take advantage of multiple CPUs or nodes in a cluster. The specific implementation naturally depends on your scope. Here are some common examples. Suppose we have the following function:
```julia
using Distributed

# Define the function to be run in parallel
function my_function(x)
    # Do some computationally intensive work
    sleep(1)  # Simulate a time-consuming computation
    result = x^2
    return result
end
```

1. @spawn and fetch are used to run a function in a separate process and retrieve the result. The @spawn macro creates a new task to run a given function in a separate process, while fetch retrieves the result. For example:
```julia
a = @spawn my_function(x)
b = @spawn my_function(y)
c = fetch(a) + fetch(b)
```

2. The @distributed macro is used for data-parallelism, where a function is executed on a data set that can be split into smaller chunks that can be processed independently. For example:
```julia
# Define a range of input values to pass to the function
input_values = 1:10

# Use @distributed to parallelize the computation across available processes
@distributed for i in input_values
    result = my_function(i)
    println("Result for input $i: $result")
end
```

3. The @parallel macro is used for task-parallelism, where a set of independent tasks are executed in parallel. For example:
```julia
# Define a range of input values to pass to the function
input_values = 1:10

# Use @parallel to parallelize the computation across available processes
results = @parallel (+) for i in input_values
    my_function(i)
end

# Print the sum of the results
println("Sum of results: $results")
```

4. If you want to specify the number of CPU cores to use in Julia, you can do so using the `addprocs` function. This function adds worker processes to the current Julia session, allowing you to distribute work across multiple CPUs. The number of worker processes you add determines the number of CPU cores that will be used. This is particular useful when you share a virtual machine with other people. Here's an example:
```julia
# Specify the maximum number of CPU cores to use
max_cores = 4

# Add worker processes up to the maximum number of cores
nprocs() < max_cores + 1 && addprocs(max_cores - nprocs() + 1)

# Define a range of input values to pass to the function
input_values = 1:10

# Use pmap to run the function in parallel with up to the maximum number of cores
results = pmap(my_function, input_values, batch_size=1, distributed=true, on_error=rethrow)

# Print the results
println(results)
```

We use `pmap()` to run the function in parallel with up to the maximum number of cores. The `batch_size=1` argument specifies that each input value should be processed separately (rather than in batches), while `distributed=true` tells `pmap()` to use all available worker processes. The `on_error=rethrow` argument tells `pmap()` to re-throw any errors encountered during processing.



