* Small feedback on the release of 1.10.0
* Big Operators over Setoids (issue [#407](https://github.com/math-comp/math-comp/issues/407))
* PR [#270](https://github.com/math-comp/math-comp/pull/270)
* Organization of fortnightly mathcomp (= who does what when)

# Minutes

* Small feedback on the release of 1.10.0:
  * Yves reports that the documentations of the release needs some improvements and that there was a problem when writing the CHANGELOG (broken link which was not tested)
  * Yves is volunteering to participate to the next 2 release to polish the documentation of the release process.
    We need to find a second person for each of them.
* Big Operators over Setoids (issue [#407](https://github.com/math-comp/math-comp/issues/407)):
  * it could be an external library since the definitions of bigop are the same
  * replacing bigop lemmas with it could cause either compatibility issues (if there is a problem with setoid rewrite) or performance issues (if setoid rewrite does not notice that it could use substitution of Leibniz equality instead).
    However it is not clear there is a problem. We should make sure whether there is one or not.
  * it could be integrated by code duplication, and we could use the module to disambiguate between the leibniz and setoid versions.
  * we should make tests
* PR [#270](https://github.com/math-comp/math-comp/pull/270)
