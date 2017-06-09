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
## How to use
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
# Advanced
* [Advanced binding](https://developer.android.com/topic/libraries/data-binding/index.html#advanced_binding)
* [Setter](https://developer.android.com/topic/libraries/data-binding/index.html#attribute_setters)
* [Converter](https://developer.android.com/topic/libraries/data-binding/index.html#converters)