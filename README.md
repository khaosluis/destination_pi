# DESTINATION_PI
This is a prediction model that implements the Montecarlo method to simulate "dart-throwing" for estimating the value of _pi_, taking a circle inscribed into a square and deducing the geometric relationship, then it generates a set of 1000 pseudorandom numbers, _m_, within the boundaries of the square, and does a _M_ number of _m_ simulations to show the mean distribution of the _m_ values. After that, a pair of histograms are shown and further study of the normal distribution function (a.k.a. gaussian function) is done and explained.

# HOW TO USE THE MODEL
(You must have python installed on your drive in order tu run the code.)
- Download the repository or git clone https://github.com/khaosluis/destination_pi
- On the command prompt (cmd), navigate to the repo local diectory and run: pip install -r requirements.txt (it will install the required libraries)
- In the same directory, run: python -m notebook estimpi_pi_code.ipynb (depending on your python version you'll have to enter 'py' instead of 'python'). A new window will open on your browser with the Jupyter Notebook GUI.
- Once the code is shown, click on the upper menu bar: Run -> Run All Cells.
- An input field will show, asking for the number of simulations, _M_. You can enter different values every time you run the code, to study the gaussian function and see how the amount of simmulations affects the shape of the curve and the estimator precision.
- A PDF is also uploaded, that explains the maths and statistics concepts and formulas behind this model. 

# MODEL LIMITATIONS
- Increasing _M_ to more than 10000 may crash your PC or take long times while consuming quite CPU memory, it's best to run the code on a cloud server (i.e. Runpod.io) with this simulation amount, in order to avoid this issue.
