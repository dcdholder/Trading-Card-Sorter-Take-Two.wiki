# Before the parts are ready

- Write a rough implementation of MockRecognizer
- Finish writing ordering.py
- Write all the unit tests for ordering.py
- Write all the unit tests for integration.py, injecting mocks of Recognizer and Device
- Get recognition.py running (easier said than done)
- Write all the unit tests from recognition.py
- Write integration/functional tests at the API level, injecting mocks of Device and Recognizer into SortJob
- Then write some which only use a mocked Device
- Write a new mock of Device which treats directories as the input and sorting trays
- Write and videotape demo using the new Device mock, which
  - shows the movement of cards in the trays for a full sort without interruptions
  - shows how sorts can be paused, resumed and stopped
  - shows how sorts can be canceled (returning the cards to the input tray)
  - demonstrates operation with multiple test loads, showcasing any shortcuts for certain card patterns
- Write a frontend application (React Native?) for issuing SortJobs.
- Using two VMs (one representing the sort server and the other representing the Android device), do the same demo as before, but replace the automated REST API calls with calls originating from the frontend. Videotape it.
- Add any other functional improvements as you go along (better card recognition, sorting optimizations).

# After the parts are ready