Welcome to the JEMLA wiki!
                                                             	# How to use JEMLA?
	
          4 February 2015
JEMLA v. 1
	Narges S. Bathaeian
narges.s.bathaeian@gmail.com
bathaeian@basu.ac.ir
http://profs.basu.ac.ir/bathaeian
	

JEMLA is a Java package for calculating information entropy in machine learning applications.
JEMLA is an open source package. It has an efficient object oriented design which helps developers to start their machine learning projects easily. It offers a simple way for storing datasets and some algorithms for preprocessing them.
JEMLA for users
JEMLA for developers
JEMLA for users
1-	Install JRE
2-	Prepare the input dataset. It can be in ARFF format or a text file with a specification file. For further information, read the Input Format section.
3-	Make a batch file to run JEMLA. Input arguments are:
a.	Path and name of the input file.
b.	Path and name of the spec file. If input file is in ARFF format then just type a -.
c.	Path and name of the output file. Result of calculation of entropies would be written at this file.
d.	Letter “a” followed by list of indexes of features for calculating entropy. If after letter “a” the word “all” appears then entropies of all features will be calculated.
e.	 Letter “i” followed by method of handling missing values. Each implemented method has an index:
	i0: Ignore missing values.
	i1: For categorical features, replace missing values with most common value; for numerical features, replace missing values with mean value. 
	i2: In each given class or concept, perform method i1 individually. 
	i3: Find the used values of the feature for each given class and sort them based on the rate of their uses. Missing values would be replaced with different values and not most common values. Therefore the rate of a value accounts for the fraction of missing values which replaced by that value.
	i4: Perform like “i2” except that for numerical features, replace missing values with mid value. 
	i5: Perform the “closest fit” algorithm. “Closest fit” is a preprocessing algorithm in which for each instance in the dataset, finds the instance which has minimum Manhattan distance with that instance. Then replaces missing values based on matching value in the other instance.   


Figure 1 depicts needed instructions for running JEMLA in a samle.
  
Figure 1: running JEMLA

For each feature, the entropy would be calculated. If the feature is numerical, then a threshold value would be presented as well. Figure 2 depicts part of the output file resulted from running above instruct. Because all features in that dataset are categorical, numbers -9999999.0 are shown as fake thresholds.
   
Figure 2: A sample of output file


 

