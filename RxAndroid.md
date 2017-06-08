# RxBinding:
Mapping observable to an view event

Reference: https://github.com/JakeWharton/RxBinding
# Search suggestion:
When user typing text in the search box, instead of display search suggestion immediately, we will wait for a specific delay interval and only showing the last one
```java
RxTextView.textChangeEvents(inputSearchText)
    .debounce(400, TimeUnit.MILLISECONDS)
    .filter(changes -> isNotNullOrEmpty(changes.text().toString()))
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe(getSearchObserver());
```
`RxTextView.textChangeEvents` is a handy method provided by [RxBinding](https://github.com/JakeWharton/RxBinding) library to creating observable for `EditText onTextChanged` event

`debounce` operator is used to schedule when to emitting message to observer
# Form validation
_Form validation is extremely easy with RxAndroid_
* First, we create observable for each input field (for example: username and password):
```java
Observable<CharSequence> emailChangeObservable = RxTextView.textChanges(mEmailField).skip(1);
Observable<CharSequence> passwordChangeObservable = RxTextView.textChanges(mPasswordField).skip(1);
```
Similar to search suggestion example, we use `RxTextView.textChanges` to create observable that is mapped to `EditText onTextChanged` event

`skip` operator will skip the first item (because onTextChanged will be fired the first time when activity opened)
* Next, combine two observable using `Observable.combineLatest`
```java
Observable.combineLatest(emailChangeObservable, passwordChangeObservable, new BiFunction<CharSequence, CharSequence, Boolean>() {
    @Override
    public Boolean apply(@NonNull CharSequence email, @NonNull CharSequence password) throws Exception {
        boolean validEmail = Patterns.EMAIL_ADDRESS.matcher(email).matches();
        if (!validEmail) {
            mEmailWrapper.setError("Email is not valid.");
        } else {
            mEmailWrapper.setErrorEnabled(false);
        }

        boolean validPassword = password.length() > 6;
        if (!validPassword) {
            mPasswordWrapper.setError("Password is not valid.");
        } else {
            mPasswordWrapper.setErrorEnabled(false);
        }

        return validEmail && validPassword;
    }
})
```
`combineLatest` operator will combine the latest item emitted by each Observable via a specified function and emit items based on the results of this function
* Finally, register an observer for this observable, get the validation result in `onNext()`
