# Technical debts
* [Android MVP](https://antonioleiva.com/mvp-android)
   * Output: wiki, sample
* [Android Databinding](https://developer.android.com/topic/libraries/data-binding/index.html)
   * **Should combine MVP and Data binding?**
* [RxJava](https://github.com/ReactiveX/RxJava)
   * Reactive = Observable + Operator + Scheduler 
   * Observer grammar: onNext * (onError | onComplete)?
   * Sample of operator: create, concat
   * Output: wiki (apply RxJava on Android), sample
* [Dagger](https://github.com/google/dagger)
   * Output: wiki, sample
  
# Purpose
Use the above technical knowledge to assess the current structure
* Good: 
   * What have been done?
   * How to apply?
* Bad:
   * What's wrong?
   * How to improve?

# Concerns
* Dagger is not used
* Apply Dagger to apply dependency injection for related Android component (Activity, Fragment)? Should or should not?

