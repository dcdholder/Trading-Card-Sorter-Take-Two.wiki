# Functional Testing

The first kind of functional testing we'll do will be similar to our integration layer testing. That is, we'll be mocking the device layer and the recognition layer to keep our tests quick and repeatable (deterministic is not quite the right word). The only major difference is that we run the test job through the API layer. We'll be testing for accuracy and speed of sorts given a small number of test loads, and look at the effects of issuing requests during operation. Tests will be pass/fail. These tests should only take a few seconds to run.

The second kind of functional testing will use a similar environment to the first, but with a non-mocked recognition layer. We'll be using small test decks for this, given that it takes fractions of a second to read each card. Tests here will be fuzzier, in keeping with the uncertainty factor of the image recognition process. We'll test that the sort is able to complete before a reasonable timeout (without concern for the real-world runtime), then collect performance metrics (most likely in terms of accuracy only).

With a mock implementation of the device, all these tests can be run before most of the mechanical aspects have been worked out.

# Unit Testing

## API Layer

The API layer is unit-tested with a simple mock of the integration layer. The integration layer mock is simplified enough that no other real component is exposed.

Requests are tested at the application level to confirm that invalid input is rejected (in the case of a 'start' request), that everything returns the expected output, and that only the implemented request types can be called.

## Integration Layer

The integration layer is unit-tested with a mock of the device layer and a mock of the recognition module. The device layer is mocked since running on real hardware would require the physical implementation to be complete and networked, and it would be incredibly slow. The recognition module is mocked to keep the test results repeatable regardless of recognition accuracy enhancements, and again to meet time constraints.

## Device Operation Layer

Most of the testing for this part is likely to be real-world trial and error.

## Recognition

On an integration level, this will involve pushing large numbers of high-resolution images of known identity (images with filenames corresponding to the card names, in directories corresponding to the sets) through the recognition gauntlet as a batch, and confirming that the output is "close enough" to the input.

We'll want to test the OCR output matcher in a number of ways -- at a low level by feeding it mangled textual data spread out over multiple fields, reconstructing the card data when every combination of 1 or 2 fields is missing and the OCR output is otherwise perfect, etc.

I'll also want to get a feel for the hardiness of the image prep -> OCR pipeline by adding various defects to the image. I'll want to show that you get reasonable output from the process even when certain fields are blocked or blurred. I'll also (preferably) want to show that the process is able to detect cards that are flipped on their backs or upside down.

# Frontend Testing

Frontend testing will use a VM running Android, running the control application. For UI testing, click through everything in Watir (or something similar) and confirm that it spits out the right requests with the right content to the right device. We'll want to set up a virtual network of at least three devices -- one running the frontend, one posing as the device we want to communicate with, and at least one other decoy device so that we know we're doing device discovery right.

I'm a little fuzzy on the details right now.

# End-to-end Testing

The trickiest part will be implementing automated tests for the real device. We'll have to use an Android VM communicating with the physical device over Wi-Fi. Very fuzzy on how this will be done, at the moment.