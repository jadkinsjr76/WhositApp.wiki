# Quiz Algorithm: 

The user creates questions, answer key, and answer set for each question. A user can specify a max of 20 questions.

* Max number of questions per quiz is 20.
* Max number of answers per question is 5 (A,B,C,D).
* Max number of results per quiz is 8.

For the entire quiz, the user will specify a list of results. The user can specify a max of 8 results.

##### Example Results for Princess Quiz:

* Belle
* Pocahontas 
* Mulan
* Cinderella
* Snow White
* Aurora
* Ariel
* Jasmine

The users will create and enter their own questions. The user can specify a max of 20 questions.

##### Example Question 1:
What is your favorite color?

They will then create a set of answers for that specific question. A user can specify a max of 4 answers per question.

##### Example answer:
A) Blue

B) Red

C) Tacos

D) None of the above

Then for each answer they will select a result to go with it. When the audience takes a quiz and answers a question, he/she will get a +1 to a result that the quiz creator specified.

##### Example answer Key To Question:

A = +1 to Belle

B = +1 to Pocahontas

C = +1 to Mulan

D = +1 to Cinderella

Here is a full example because it might be better to see this in action.

-----------------------------------------------------
### Sample Quiz: (5 Questions)

#### Question 1: What is your favorite color?

**A) Red**

B) Blue 

C) Tacos

D) None of the Above

#### Answer Key for Question 1:

**A = +1 to Belle**

B = +1 to Pocahontas

C = +1 to Mulan

D = +1 to Cinderella

#### Totals After Question 1:

**Belle = 1**

Pocahontas = 0

Mulan = 0

Cinderella = 0

Snow White = 0

Aurora  = 0

Ariel = 0

Jasmine = 0

#### Question 2: What would you rather own? A dog or a cat?

A) A dog of course!

**B) Kawaii neko desu.**

C) Neither, they both suck.

#### Answer Key for Question 2:

A = +1 to Ariel

**B = +1 to Snow White**

C = +1 to Mulan

#### Totals After Question 2:

**Belle = 1**

Pocahontas = 0

Mulan = 0

Cinderella = 0

**Snow White = 1**

Aurora  = 0

Ariel = 0

Jasmine = 0

#### Question 3: What is your favorite school subject?

**A) Math**

B) English

C) Computer Science

D) Biology

#### Answer Key for Question 3:

**A = +1 to Snow White**

B = +1 to Pocahontas

C = +1 to Cinderella

D = +1 to Jasmine

#### Totals After Question 3:

Belle = 1

Pocahontas = 0

Mulan = 0

Cinderella = 0

**Snow White = 2**

Aurora  = 0

Ariel = 0

Jasmine = 0

#### Question 4: Would your rather spend your time indoors or outside?

A) Indoors

**B) Outside**

#### Answer Key for Question 4:

A = +1 to Snow White

**B = +1 to Pocahontas**

#### Totals After Question 4:

Belle = 1

Pocahontas = 1

Mulan = 0

Cinderella = 0

**Snow White = 2**

Aurora  = 0

Ariel = 0

Jasmine = 0

#### Question 5: What is your clothing style?

A) Fabulous Goth

B) Pretty Punk

C) Pink and Preppy

**D) Oh-so-totally Vintage**

#### Answer Key for Question 5:

A = +1 to Snow White

B = +1 to Snow White

C = +1 to Cinderella

**D = +1 to Snow White**

#### Totals After Question 5:

Belle = 1

Pocahontas = 1

Mulan = 0

Cinderella = 0

**Snow White = 3**

Aurora  = 0

Ariel = 0

Jasmine = 0

**"Congrats! Your inner princess is Snow White!"**

-------------------------------------------------------------

As you can see by that last question, the quiz creator can choose to have a result represented multiple times in a set of quiz answers.

Also, while not demonstrated in this example, if a tie between multiple results occur then the final result is randomly generated from the tied results. So if Snow White, Jasmine, Ariel, Belle, and Pocahontas all tied after this 5 question quiz, then one of those 5 results would be randomly selected.