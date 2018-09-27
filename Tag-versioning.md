The Unilinks web page uses the GitHub API to get the latest tag of Unilinks.
Since the API returns the tags in reversed alphabetical order the versions need to be ordered accordingly.

The version consists of `year.semester.version` with the following properties:
 - Year with two numbers (`yy`)
 - summer or winter semester as `s` or `w`, each year begins with summer
 - version number if changes need to be made within a semester (0-9)

Example from summer 2017 to summer 2018
```
17.s.0
17.s.1
17.s.2
17.s.3
17.s.4
17.w.0
17.w.1
18.s.0
18.s.1
18.s.2
```