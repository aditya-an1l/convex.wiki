# Welcome to the convex wiki!!!

## Workflow of the project

<img width="800" height="600" alt="Pasted image 20251104194402 1" src="https://github.com/user-attachments/assets/091257ec-2145-4344-bc6c-20826f655b6c" />

***


## IDEAS
 
***

1. Using some symbol like backtick \` to differentiate between keyword and name (variables, classname) 
    Eg: Keyword: if 
        Name: `ClassMs {}
    
    This makes very easy for developer or parser to differentiate between keywords and names  
  
2. Use auto suggestions to minimize user side error
3. Users can add their custom vocabulary for keywords mapping 
    This makes the product customisable for the user's own vocabulary. 
4. Users can contribute to add the vocabulary in main database, by requesting the project handlers


**Dear contributors and developers** - We are open to insights and criticism

***
## Call to Contributors

**Target contributors**: API logic designer

### 1) Feature to allow user contribute in enriching json file
**MVP**: Take input and update changes in dummy json, make sure pre existing data is not tampered
Make an api using fastapi 
1) Take input from the user
2) Store the details of metadata like Language, Corresponding key word etc along with data(sort it out) till the admin reviews
3) After admin accepts -
4) Use meta data and update the right json language file


**Target contributors**: Web keyboard designer, Language keys expert , Key and Letters mapping logic designer

### 2) Make a custom keyboard which displays key according to the selected language
**MVP**: Workable for Hindi language
1) Take input from the user
2) Store the details of metadata like Language, Corresponding key word etc along with data(sort it out) till the admin reviews
3) After admin accepts -
4) Use meta data and update the right json language file


**Target contributors**: Backend logic developer

### 3) Make a translator for java !!!
**MVP**: Workable for hindi => java syntax with current hindi.json and transliteration module
1) Take ms_trail.py and approach.py as inspiration
2) Start making the code
3) If you find any novel or deprecated approach while making the product, feel free to bring it to the maintainers notice!!!

### 4) Find efficient way to store and parse over data of lang_packs in json
**MVP**: Parse through multi possible values => return corresponding correct value
1) Take an example of other language word (Hindi)
2) Search through all possibilities (find which way of search is best)
3) Return right paired value
4) If not found return error

=> Feel free to approach at the time of queries.

***
## Current Progress
<img width="431" height="663" alt="image" src="https://github.com/user-attachments/assets/6ba57751-0f98-4cd1-92fb-ad7665480949" />

<img width="431" height="663" alt="image" src="https://github.com/user-attachments/assets/a3e2df7d-d02f-422e-abf1-8831cfba87d2" />                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   

### Result on execution:
<img width="418" height="232" alt="image" src="https://github.com/user-attachments/assets/9be763ce-724f-4dd0-ab5b-3d28506b3dd9" />
                