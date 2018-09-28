# Short Name 
Get recommendations by linking structured & unstructured data

# Short Description
This pattern takes you through end to end process of integrating structured data & unstructured data to generate recommendations using a custom algorithm which is configurable & scalable. 

# Offering Type
Artificial Intelligence & Data Science

# Introduction

Processing unstructured data coming in different data formats has many challenges with respect to data extract & using the outcome to help us take informed decisions however the related data would be in the structured format. It would be time consuming process to check both data sources manually for inference and that is where this pattern will be handy. We will showcase a configurable process which will help in merging the different data sources and expedite the process of decision making. We have taken the example of HR recruitment process where we use the candidate's resume to be compared with job description & candidate database to identify the best suited candidate for a given job profile. This will help the HR to develop an efficient recruitment plan. We will be using Watson Studio & Watson NLU to solve this use-case.

We will highlight how to relate the data from two different sources which will help in taking informed decisions for process optimization & risk mitigation.

# Authors

By [Sharath Kumar RK](https://www.linkedin.com/in/sharath-kumar-52aa2562), [Neha Setia](https://www.linkedin.com/in/neha-setia), [Manjula G Hosurmath](https://www.linkedin.com/in/manjula-g-hosurmath-0b47031)

# Code

https://github.ibm.com/sharrkum/optimize-hr-recruitment-process

# Demo

  N/A

# Video

  https://youtu.be/wj39DepBVBg

# Overview

In this code pattern, we will demonstrate a methodology to integrate structured data & unstructured data to generate insights. Processing unstructured data coming in different data formats has many challenges with respect to data extract & using the outcome to help us take informed decisions however the related data would be in the structured format. It would be time consuming process to check different data sources manually for inference and that is where this pattern will be handy. We will showcase a configurable yet scalable process which will help in merging the different data sources and expedite the process of decision making. We have taken the example of HR recruitment process where we use the candidate's resume to be compared with job description & candidate database to identify the best suited candidate for a given job profile. This will help the HR to develop an efficient recruitment plan. Our motto is to select the right candidate which helps in risk mitigation for the organization thereby enhancing the ROI and increases the credibility for the recruitment process. We will be using Watson Studio & Watson NLU to solve this use-case.

When the reader has completed this code pattern, they will understand how to:

* Establish a relation between unstructured data & structured data for generating insights & recommendations.
* Extract and format unstructured data & structured data using configurable Python functions.
* Use a configuration file to specify the job requirements to initiate data processing for a job profile.
* Use IBM Watson Natural Language Understanding API to extract metadata from documents in Jupyter notebooks.
* Create and run a Jupyter notebook in Watson Studio platform.
* Use Object Storage to access data and configuration files.
* Display the processed output along with recommendations in Watson Studio.

Some of the other use cases where this methodology can be applied are listed below.

> Drive optimization in the insurance domain by evaluating the information from the claim forms and new applicant forms.

* Ensure the application of best practices with rules-driven processes applied across lines of business, products and geographies.
* Automate core claim processes with intelligent case management so that claims operations function at the highest level of efficiency.
* Drive policyholder retention through intent-driven processes that adapt and respond dynamically to each claimant interaction to deliver the best outcome.

> Enhance the efficiency of spare parts in the automobile industry to reduce warranty claims by taking the customer feedback after the service.

Identifying the key parts causing the failure. Collecting failure descriptions to include:

* Complaint (operating condition report or symptoms)
* Cause (root cause or physical description)
* Corrective action (work accomplished)

Consolidate Warranty Systems & Processes. Minimize the number of automobile spare parts returns resulting in good inventory management. 

# Flow

![](https://github.com/IBM/generate-insights-from-data-formats-with-watson/blob/master/doc/source/image/architecture.png)


## Included components

* [IBM Watson Studio](https://www.ibm.com/cloud/watson-studio): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* [IBM Cloud Object Storage](https://console.bluemix.net/catalog/infrastructure/cloud-object-storage): An IBM Cloud service that provides an unstructured cloud data store to build and deliver cost effective apps and services with high reliability and fast speed to market.

* [Watson Natural Language Understanding](https://console.bluemix.net/catalog/services/natural-language-understanding/?cm_sp=dw-bluemix-_-code-_-devcenter): A IBM Cloud service that can analyze text to extract meta-data from content such as concepts, entities, keywords, categories, sentiment, emotion, relations, semantic roles, using natural language understanding.

## Featured technologies

* [Data Science](https://developer.ibm.com/code/technologies/data-science/): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.
* [Analytics](https://developer.ibm.com/code/technologies/analytics/): Analytics delivers the value of data for the enterprise.
* [Python](https://www.python.org/): Python is a programming language that lets you work more quickly and integrate your systems more effectively.
* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.

# Blog

There would be times where we wonder how does the data collected in unstructured form processed and what would be the benefit for the end user. Can we relate the labelled data and the unstructured data for natural language processing which can produce good results helping in maximizing the inference, saving time and effort? Can we minimize the manual effort and make it automated? The answer is Yes! We are catering to one of the biggest challenges in the field of data science to merge structured and unstructured text to generate recommendations which can help reduce the effort to find the best fit candidate for the job profile using our custom algorithm which is configurable & scalable. Our solution using Watson Studio & Watson NLU caters to different data formats & data sources which is processed for best possible results and helps in taking informed decisions. Our motto is to select the right candidate which helps in risk mitigation for the organization thereby enhancing the ROI and increases the credibility for the recruitment process. We will also demonstrate how to optimize the search query by reviewing the generated recommendations which can provide more opportunities to evaluate different options for short listing the candidates. 

Our aim is to enable developers who want to learn a new method for scanning the text across different document formats and establish a relation with the data stored in the structured format in a database. 

View the entire [Optimize HR Recruitment Process](https://github.com/IBM/generate-insights-from-data-formats-with-watson) pattern, including demos, code and more. 

# Links
* [Artificial Intelligence](https://developer.ibm.com/code/technologies/artificial-intelligence/)
* [Data Science](https://developer.ibm.com/code/technologies/data-science/)
* [Analytics](https://developer.ibm.com/code/technologies/analytics/)
* [IBM Watson Studio](https://www.ibm.com/cloud/watson-studio)
* [Python](https://www.python.org/)
* [Jupyter Notebooks](http://jupyter.org/)