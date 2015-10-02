#compare-Cell-Invasiv-o-Measures

This function analyzes and compares the results obtained with Cell-Invasiv-o-Meter.
It reads the *.mat* files, hypothesized to be all in the same folder and named following the scheme
**id_timepoint.mat**.

It then computes the percentual area change (normalized to the control at the first time point), and the invasivity of the population as the mean area change between two consecutive time points, normalized to the control.

## Requirements:
- MATLAB,The MathWorks, Inc., Natick, Massachusetts, United States.

## Syntax:
- [areaDecrease,invasivity]= compareCellInvasivOMeasures(folderMAT,control,conditions,timepoints)

**Example:** 

[areaDecrease,invasivity]=compareCellInvasivOMeasures('~/Documents/experimentFolder/','CNT',[COND1;COND2;...],[TP1;TP2;...])

##Results:
This function returns the area decrease (normalized to the control at the first time point) both in graphical (image below) and numerical form.
![test2](https://github.com/MarilisaCortesi/Cell-Invasiv-o-Meter/blob/master/Histogram.jpg)
The data are represented with a bar plot grouped according to the condition to which they refer and in crescent time order. The numerical output is a matrix in which each line represents a condition (where the first one is the control and the others are ordered as in the input vector), and each column represents a time point, with the exception of the first one (there is no area change at the initial time point).

The second output is given just in numerical form and represents the invasivity of the population as the average area change between two consecutive time points compared to the control. 