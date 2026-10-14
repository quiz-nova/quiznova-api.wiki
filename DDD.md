When I was reading in learning domain driven design from Valda Knovon

i notice i invest a lot of time to make some CRUD some dashboard in quite a long time; it is supporting domain, not core domain

Like the creation of the STUDENT ADMIN INSTRUCTOR COURSES, I mean the data entry forms, basic information

I was learning components in Angular and how to make reusable components and integrate some sort of ui lib; it was my first time so I promise I will never invest time in this again because it is very bad to invest time in somthign doen't add any value. Of course, the system doesn't have meaning without them, but I can do them quickly in the remaining time or in the future

The point here invest you time in something would add value for you and your business

For example, in the same book I'm learning something new called event sourcing. I don't really remember the details right now; I will review this point, but it gives you auditability and can restore the object in any state you want you reply the events that happened to the object to reach the current status

It is very suitable for the core domain here because the quiz attempt is really some sort of events

student starts quiz

solve first question
flag the second
skip the third
solve the fourth
change the answer for the fourth
delete the answer of the one


So, if it is a real business i would have an idea for adding somthig in the UI act like a VAR the instrctor can press sombuttong see what the student made to reach the curent result

Of making some sort of ML work, but this is much more complex than the patterns that the students made in the quiz while they were solving it is complex because this is the core domain; this is the added value, but I didn't do that because I have a lot of things to do, and this is not a real business, so I don't think it adds value