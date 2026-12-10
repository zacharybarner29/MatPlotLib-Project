# MatPlotLib Project
Hypothesis: States with higher maximum speed limits have higher fatal vehicle crash rates (fatal vehicle crashes / registered vehicles in state).
Conclusion: Most states with higher maximum speed limits have higher crash rates; however, some states do not follow this trend due to other factors.

##  Graph 4 Overview 
Using ChatGPT, I created a geographic heat map showing the crash rate for each state. The darker the color, the higher the crash rate. This graph generally supports my hypothesis because most states that have higher maximum speed limits also have higher crash rates. This trend is especially prevalent in the southern states. However, some states like Montana and South Dakota have higher speed limits but lower crash rates.

## Challenges I Ran Into
To create a line of best fit, I needed to multiply each speed limit in a list by a constant. I could not do this with the Matplotlib library without making a whole new list, so I used the NumPy library. This allowed me to use the ".array()" method to multiply each value in the list by the constant.

## What I'd Improve With More Time
If I had more time, I would gather a broader range of data, including all crashes rather than just fatal ones, and average speed limits rather than the maximums. I would also include graphs of individual factors, such as which states had the highest population densities.

Made by Zachary Barner — https://github.com/zacharybarner29 
