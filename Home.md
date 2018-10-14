Notes:

After Matlab 2016, they start to allow putting functions in the same m file, which is great.

Matlab still sucks on plotting log scale bar plots. You just cannot define upper and lower bounds for each bar.


1. TOC

It is a lot of pain to deal with CSV files from TOC analyzer, largely due to the fact that GE coded their CSV file with UTF16LE (Matlab does not like it).

In mergeTOC.m, I included a nice function which can sort out all file names, to allow chronicle merging. 

2. Pandora

L3a
deal with files in each day, then merge them into one big file.

L3b
deal with the file sent out by Joe.

3. LWCC
plot absorbance spectrum

4. MOUDI
plot log distribution of aerosols

5. NCORE data
One has to download data from EPA site:
https://aqs.epa.gov/aqsweb/documents/data_mart_welcome.html

https://aqs.epa.gov/api

