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
https://github.com/MarilisaCortesi/Cell-Invasiv-o-Meter/blob/master/Histogram.jpg