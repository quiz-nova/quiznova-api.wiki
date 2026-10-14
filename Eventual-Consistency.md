After I migrated (see [[From Relational Modeling to Document Modeling]]), I solved a big issue with the joins. I have more issues with normalization because the document, by definition, is in one place, but some sort of normalization, like keeping the instructor name in the document to prevent making one more join in MongoDB, or keeping the data normalized

So I chose to denormalize to get ultra performance because it is a learning project; it doesn't matter a lot, but if this real business, we need to know what the intended behavior is based on the business requirements

We could also make it denormalized, and when the instructor changes his name, we send a message and eventually edit all his names that ended up in the quizzes, so we set a nice middle ground