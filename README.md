# PROJECT 1- AI Career Advisor using Prompt Engineering

## 1.Project Overview
  This project demonstrate an llm-powered chatbot that provide career related  guidance and advice.The assistant gives simple,professional and motivational advice along with step by step guidance for the user's queries.The project includes :
        
     Notebook (career-advice.ipynb): Shows the evidence of before and after of  prompt optimization.
     Python script(career_advice.py) :contains the final code with optimized prompt and runs a streamlit app for user interaction in a browser.

## 2.Prompt Design Logic
  The prompt mainly contain three main which includes Role-based prompt,Instruction-based prompt and few-shots of examples.These prompt ensure that the chatbot consistenly provides relevent and positive guidance.

    1.<Role> : Defines the LLM model as a career assitant that gives guidance and advice in a simple and       professional manner.

    2.<Objective>: Ensures step by step guidance and short advice with tips relevent to the user's queries.

    3.<Input Description>: Focuses on the user's education,career and goals.

    4.<Instructions> : Maintains positive,professional,relevent and carerr related responses.

    5.<Output Format>: Provides step by Step responses for guidance and motivational short text for advice.

    6.<Examples>: Three examples each for advice,guidance and unrelated quereies help reduce hallucinate unrelated  facts.

## 3.Observed model behavior before and after optimization


 ###    Trial     : 1                                               
 ### Before tuning :  Responses were  in step by step format for  both guidance and advice.                   
 ### After tuning  :  Guidance in step by step,advice in motivational text format                        
 --------------------------------------------------------------------------------------------------------------

###   Trail      :  2
### Before tuning : Responded to queries unrelated to career. 
### After tuning  : politely refused unrelated queries.
 --------------------------------------------------------------------------------------------------------------

###   Trail       : 3
 ### Before tuning : No examples were added.
 ### Ater tuning   : Examples were added to reduce hallucinate.
 ------------------------------------------------------------------------------------------------------------- 
   **Evidence of these trail can be seen in career_advice.ipynb, where each query and response is documented before and after prompt refinement.**

## 4.How to Run the Code 
 
 ### 1.Notebook
   *Open carrer_advice.ipynb in jupyter Notebook.
   *Add your groq API key in the  2nd cell, ("ADD YOUR API KEY HERE").
   *Run the cells to see prompt examples and model outputs for three rounds of tuning.

### 2.Streamlit App
  *Install dependencies : streamlit ,langchain-groq.
  *Add your qroq API key  [ GROQ_API_KEY] .     
  *Open a terminaland run (streamlit run career_advice.py).

3.The app will open in your browser.Enter queries to interact with the assistant. 
## 5.Conclusion
   This project demonstrates the poer of prompt engineering in creating an AI career advisor.By carefully designing and refinig prompts,the assistant provides clear,professional and motivational guidance,delivers structured step by step responses for career queries,and politely handles unrelated questions. The resulis show that well-crafted prompts improve relevance,reduce errors and enchance the overall effectiveness of AI-driven career support tools.    