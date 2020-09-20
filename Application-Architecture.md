## Application Architecture
The implementation of the application is done using a MVVM architechute which helps to separate the data repository layer, business logic layer and UI.
There are various benifits of using such an architecture as it helps build clean, maintable and resulable code.
The below diagram depicts the flow of data and gives insights on the architecture.

<p align="center">
  <img width="500" height="200" src="https://github.com/anuj1995/FetchRewardsExercise_Android/blob/master/images/ArchitectureDiagram.png">
</p>

### What is MVVM?
Model-View-ViewModel architecture consists of 3 parts.
* The View gets user’s actions and sends to the ViewModel, or listens live data stream from the ViewModel and provides to the users.
* The ViewModel gets user’s actions from the View or provides data to View.
* The Model abstracts the data source. View and ViewModel uses that on data stream.





