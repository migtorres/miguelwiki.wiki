# Methods

* squeeze


# Regular Expressions

* =~ (or =! for negative)
Returns character offset at which the match occurred
This also means true/false
Can be  also .match which returns a MatchData object

e.g.
`/cat/ =~ 'dog and cat' #=> 8

* str.sub
Substitutes pattern when it first match
`str = "dog and cat"
str.sub(/cat/,'rat')
puts str
'dog and rat'`

* str.gsub
Same but for all

* %r{dog}
Same as /dog/ but better for using forward slashes

* options
immediately after terminator on string literals or as an extra argument on Regexp.new

** i Case sensitive
** o Substitute once
** m Multiline mode
** x Extended mode


* MatchData
Object returned. .prematch gets the strings before the match and .postmatch gets the strings after the match.

* Anchors ^ $ \A \Z \b
/^option/ only if it is in the beginning of line
/option$/ only if it is in the end of line
/\Aoption/ only beginning of string
/optionZ/ only in the end of string
/\boption/ word boundaries
/\Boption non word boundaries

* Character Classes []
[aeiou] matches a vowel
[a-e] all characters from a to e

