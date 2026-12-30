![alt text](images/image.png)
![alt text](images/image-1.png) this is  called as golden data set this is  create manully  for testing purpose this is mainly use at build a dataset stage

![alt text](images/image-2.png)
![alt text](images/image-3.png)
![alt text](images/image-4.png)
according to this statement the multiple eval can take place on single worflow or agent
<br>
![alt text](image-6.png)
see this there are main three  level for eval
1) component level
2) worflow level
3) entire application 
eg:- latency etc

# Risk categories

![alt text](images/image-5.png)

this consiider in on all three phase 
1) at  component level the result comming for component has quality answer , answer is safe no bad word or harmfull langauage 
![alt text](images/image-7.png)
![alt text](images/image-8.png)
![alt text](images/image-9.png)
![alt text](images/image-10.png)

# EVALS - Methods

![alt text](images/image-11.png)

# EVALS-TYPE
 there are two evals type  
 1) offline evals
 2) online evals

 ## Offline Evals
 if we apply any eval pipeline before deploning the LLM application

 ## Online Evals 
 ![alt text](images/image-12.png)

  ### online evals pipeline
   
   ![alt text](images/image-16.png)
  ![alt text](images/image-13.png)
  ![alt text](images/image-14.png)

  1) computed quantity:- which  require any  computation.eg :- huliucinaton . the workflow is like 
   ```log--->sampling---->evaluator(llm)--->dashboard```
   here sampling mean  select some conversation for eg:- out-off 50,000 we select some conversation like  1000 conversation

  2) captured quantity:- which is directly store . for  captured quantity workflow is like ```log--->>dashborad--->>alert```
  ![alt text](images/image-15.png)

  
# Benchmarks
there are diff type of benchmarks but the following phooto send must be followed by each benchmarks
for the we have taken "GSM8K (Grade school maths 8k and 8k means 8k rows)"
## there are four part in which benchmarks are excuted

### The Dataset
![alt text](images/image-17.png)
### The run configuration
![alt text](images/image-18.png)
1) zero shot :- model is not tained  to solve this question directly the question send to model
2) few shot:- in the model has first send some example how to solve th question then send the actual question to model to solve.
for ```eg:- GSM8K use 8 shot mean it  send  8  example first and then query ```
![alt text](images/image-20.png)
1) ```pass@1``` mean sending a quey to model and he has single attempt to ans that query 
2)  images/pass@k``` mean  sending a quey k-time to model it you get the right ans 
2) ```maj@k```  means sending a quey k-time to model and take the ans how frequency is high 
### The scoring method
![alt text](images/image-21.png)
1) Extraction: finding  accurate data for the ans of ai 
 for eg:- 48+24=72 we want only 72 we should extracted
### Aggregation
![alt text](images/image-22.png)
aggregation basical mean how much the total ans where correct 
for the eg:-920outoff 1000 ---->> 92% 

## Model eval using Benchmarks

![alt text](images/image-23.png)

in this we use pre-define benchmarks to test  model capability

 ### need of eval harness
 ![alt text](images/image-24.png)
  eval harness help to test a model using diff benchmark . there are pre-built libary eg:-  llm-evaluation-harness etc.


# who all run model evals

![alt text](images/image-25.png)
![alt text](images/image-26.png)