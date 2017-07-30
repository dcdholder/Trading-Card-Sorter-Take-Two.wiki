# API Layer

# Integration Layer

# Device Operation Layer

Most of the testing for this part is likely to be real-world trial and error.

# Recognition

On an integration level, this will involve pushing large numbers of high-resolution images of known identity (images with filenames corresponding to the card names, in directories corresponding to the sets) through the recognition gauntlet as a batch, and confirming that the output is "close enough" to the input.

We'll want to test the OCR output matcher in a number of ways -- at a low level by feeding it mangled textual data spread out over multiple fields, reconstructing the card data when every combination of 1 or 2 fields is missing and the OCR output is otherwise perfect, etc.

I'll also want to get a feel for the hardiness of the image prep -> OCR pipeline by adding various defects to the image. I'll want to show that you get reasonable output from the process even when certain fields are blocked or blurred. I'll also (preferably) want to show that the process is able to detect cards that are flipped on their backs or upside down.