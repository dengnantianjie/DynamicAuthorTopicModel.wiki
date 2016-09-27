The first step is to put the news data into the folder data, and then preprocess the data with the following steps:

![](https://github.com/dengnantianjie/UCL_MASTER_THESIS_NANTIANJIE_DENG_0831_new/blob/master/figures/pipeline.png)

so firstly you need to cd to data folder and run dataprepare.py to split the news into the file of title, time, tag and news body, only the data of news body will be used for model training.

Then you need to run preprocess.py, stemming.py and final_doc.py to get the clean news.

Then for the dynamic author topic model training, firstly you need to split the news into different time slices, this can be done using the python file gettime.py, the output will be used in ida.cc to set value for const int time_doc[], the output of gettime.py will obtain the splitting line of the news file and time_doc will decide which block of news will be read in for a certain time.

The way to run the cpp project can be found in doc folder, normally you need to run the command of 

lda -est [-alpha <double>] [-beta <double>] [-ntopics
<int>] [-niters <int>] [-savestep <int>] [-twords <int>] -
dfile <string> 

in the command line, for the number of authors you have to manually change in the file of model.cpp.

After you run the command you will get the outputs which will be in the data folder, perplexity.py is used to calcualated the perplexity, and docTopic.py is used to obtain the confusion matrix. 