# Refactorings Done

* The God Class smell pointed out that `ExpenseItemActivity` had a bunch of `Bitmap`-related code that could be extracted. I used the refactoring and it took the code out into a new class, which I named `DrawableBitmapConverter`. (Adam)