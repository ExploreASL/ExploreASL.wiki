Note: These are some first ideas on how we could improve our current development workflow. The following text was not discussed in the full group, yet.

## 📓 Issues

If you open a new issue for a **feature (request)** or **bug fix**, it always makes sense to think about the corresponding requirements and how to formulate them in a [document](https://en.wikipedia.org/wiki/User_requirements_document). If you want **person A** to fix `issue #001`, write down what `code X` does now and what it should do afterwards. If possible, write down how to test if the new **feature** or **bug fix** produces the desired results and/or which data can be used to test this.

### Example

The script `diagonal = getDiagonal(a,b)` is supposed to determine the length of the diagonal of a rectangle with side lengths a and b.

**Requirements:** 

1. getDiagonal should accept exactly two double values.
2. getDiagonal should return exactly one double value.
3. getDiagonal should raise an error if there are not enough input values or they have the wrong data type.
4. getDiagonal should raise an error if the values are smaller than zero.
5. getDiagonal should include a header, which appears if you run `help getDiagonal`.

**How-To Test:**

1. `diagonal = getDiagonal(4,3)` should return a value of `diagnoal = 5.0`
2. `diagonal = getDiagonal(-1,2)` should raise the error `Error: negative side length...`.
3. `diagonal = getDiagonal('a','b')` should raise the error `Error: wrong data type...`.
4. `diagonal = getDiagonal(1)` should raise the error `Error: not enough input arguments...`.
5. `help getDiagonal` should return a header text in the xASL style. 

## Pull Requests

If another person requested a feature and you implemented it, you could show that the **requirements** are fulfilled by running the **tests**, which were agreed upon. If you want reviewers to review a feature that you requested and you didn't specify tests in the issue comments, you should define the tests in your opening message of your pull request. 

## Reviews

Reviewers should run the described tests (if possible). If there are no tests, reviewers can decline to review the implemented **feature** or **bug fix**. We recommend to write down a comment and to give the issue back to the person who opened the pull request. Reviewers should **not** add additional feature requests to an existing issue. If additional feature requests are given, reviewers should (at least) formulate how to test and provide test data (if possible). If all requirements are fulfilled and only code **style** changes are requested by the reviewers, a compromise needs to be found. Reviewers could implement the desired **style** changes, which should be tested if they affect code that is not a **comment**.

