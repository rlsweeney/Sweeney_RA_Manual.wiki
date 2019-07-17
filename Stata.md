### File path issues (Windows vs Mac)
Windows filepath use backslashes ("\") while Max/Linux use forward slashes ("/"). In Stata, code can be run on either platform if you use forward slashes and surround the path in quotes. For example `do "$repodir/code/setup.do"`. 

All Stata code should employ this. 