## Hello, this is the vehicle information web app proof of concept for a particular job interview.

### Notes:
- There aren't any unit tests in the API because of my approach.
  - I can re-structure the code to contrive unit tests if necessary (e.g. add a converter).
- I added the "get vehicle by id" endpoint despite not using it in the UI as a sort of proof of concept for more restful approach
- If you want to run it locally without setting up the database, there are mock data that can be turned on by toggling a Boolean to "false" in VehicleService.cs line 22 in the API