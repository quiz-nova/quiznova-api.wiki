My brain has created a pipeline of these steps

You will make

endpoints
XXXXXRequest
XXXXXRequestMapper (this mapper is used to map the request to a command or query)
XXXXXCommand
XXXXXCommandValidator
XXXXXCommandHanlder
XXXXXDTO: this is the response that will be returned to the controller

If it is like Create Request

you will make a static factory method, and in it you will validate the input again

And finally, you will return the response or Result<Created>. I forget the system;m the meaning of the object. I treat them as dump lines

But imagine

I have QuizAttempt. I have created this with the same process I mentioned before, so I really take the input, validate it, create the object via a static factory method, and return a DTO; no interaction between the objects, no methods inside the class other than the creating, and this is bad; the objects now have no behavior 

I don't list why it is bad, but this is bad

because in real life this object doesn't created from the air it is created from interaction between two objects in the system
Youu have student and you have quiz (some instructor creates it) so someone gives you the paper(Quiz) and you start interact wiht the quiz no just create the resutl or the attempt from the air

So, instead of creating it without making,g make the two objects interact in a method called

Question.Solve(Studnet, Answer)

The result from this is a solvedQuestion; it might or might not, but it isn't our discussion here; the point is the object created via interaction, not from thin air

So instead of calling the command CreateQuestionAnswer, call it SolveQuestionsCommand; it is much better

insted of Enrollment.Create(student, course)

do this Course.Enroll(Student) and the result is the enrollment