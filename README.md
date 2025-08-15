# Main features

#Loggin
#Metrics
#Reduce the number of llm calls as much as you can
#Whener possible logic should be base on deterministic functions


#####
## Goal
##
## - Define an engine that use tools , RAG 
## - Reasoning process
## - Logging tool execution errors
###

#### Notes

#### - Inside the function if something can not be done raise an Exception, this
#### can help de llm to fix the situation
#### Apply de concept of additional_args= para pasar parámetros que son accesibles desde tools 
#### After a certain number of iterations , reflect on fact and re-plan
#### Inspecting and monitoring of Agent logs
