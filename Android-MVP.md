# MVP pattern
MVP is Model - View - Presenter.

![MVP](http://luboganev.github.io/images/2015-07-26-clean-architecture-pt3/clean_architecture_mvp.png)
* **Model** is an interface defining the data to be displayed or otherwise acted upon in the user interface.
* **View** is a passive interface that displays data (the model) and routes user commands (events) to the presenter to act upon that data.
* **Presenter** acts upon the model and the view. It retrieves data from repositories (the model), and formats it for display in the view.
# MVP in Android
MVP pattern is applied for Presentation layer in Android app
## View
It is a View Surface (interface) that abstracts away the implementation of the *UI logic*, and is typically implemented  by a **View**, **Activity** or **Fragment**

![](https://github.com/Tuong-Nguyen/PreparationEduLog/blob/master/MVP_Android.png)
### Responsibilities
* Screen **layout**
* **Animations**/transition
* Propagate **UI event** to `Presenter`
* **Navigation**
## Presenter
Implements presentation logic by directing **UI changes** and handling **user input**

![](https://github.com/Tuong-Nguyen/PreparationEduLog/blob/master/MVP_Android_Presenter.png)
### Responsibilities
* Direct **UI changes**
* Handle user triggered **UI events**
* Create and trigger **Use Case** objects (interactors in Domain layer)
* Define a **View Surface**
## Whatever
Whatever

# Android data binding
## Setup
Enable databinding in `app.gradle` file
```gradle
android {
    ...
    dataBinding {
        enabled = true
    }
}
```
## How to work
* A binding class is generated base on the layout
   * Ex: `login_activity.xml` layout -> `LoginActivityBinding` class
* Define a view model class
```java
public class User {
    private String username;
    private String password;

    public User(){
        this.username = "Test User";
        this.password = "123456";
    }
    
    public String getUsername() {
        return username;
    }

    public void setUsername(String username) { this.username = username; }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) { this.password = password; }
}
```
* Add variable to the layout for binding
```xml
<data>
        <variable name="user" type="com.example.lnthao.mvpdemo.presentation.viewmodel.User" />
</data>
```
* Binding to EditText
```xml
<EditText android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@{user.username}"/>
```
* Set binding class in view (activity)
```java
        binding = DataBindingUtil.setContentView(this, R.layout.login_activity);
```
* Set view model
```java
        User user = new User();
        binding.setUser(user);
```
### Two-way binding
* Extends view model class with `BaseObservable`
* Use **@Bindable** for getter
* Watch the change of setter by `notifyPropertyChanged(BR.username)` method
* In layout, use **@={** to binding instead of **@{**
