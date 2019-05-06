Defuzzification is the process of obtaining a single number from the output of the aggregated fuzzy set.There are several forms of defuzzification including center of gravity (COG), mean of maximum (MOM), and center average methods. The COG method returns the value of the center of area under the curve and the MOM approach can be regarded as the point where balance is obtained on a curve.
# Syntax
out=Defuzz_mom (A)
# Description
This function will return the average of all members who have maximum membership. The input of this function is a fuzzy set with dictionary Will be displayed. The output is also the target member 
# Example
If A is a fuzzy set like
A = {1:0, 2:0.2, 3:0.4, 4:0.6, 5:0.8, 6:1}

    out=Defuzz_mom (A)