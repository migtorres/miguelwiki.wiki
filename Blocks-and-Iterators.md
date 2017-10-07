# Main iterators

* .each
* .find
Finds first element. Example:
`[ 1,2,3,4,5,7,8 ].find { |v| v*v > 30 } #=> 7`

* .map/collect
Takes each element and passes into block

`["H","A","L"].map {|x| x.succ }#=> ["I","B","M"]`

* .with_index
Adds index of array

* .inject
Accumulate a value across members of a collection. 

1 - sum is set to inject's parameter and element is set to the first element of the collection. In subsequent times sum is set to the value of the previous call (e.g. 0+1=1).

Value given is the value returned by the last call

If no parameter is given it uses the first 2 elements of the collection.

I can also use a method (e.g. :+) to apply to all values in a collection

`[1,3,5,7].inject(0) {|sum,element| sum+element}
 => 16
[1,3,5,7].inject(:+)
=>16`

# Implementing Iterators
Value is passed to iterator and the variable f receives the value passed by yield.

`def fib_up_to(max)
  i1,i2=1,1
    while i1 <= max
     yield i1
    i1,i2 = i2, i1+i2
  end
end

fib_up_to(1000) { |f| print f," " }
1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987`

# Procs and Lambdas

A block can be converted to an object, stored in variables and then invoked later. If the last parameter in a method has a & as prefix Ruby looks for a code bloke whenever the method is called. The code block is converted into an object of the class Proc and assigned to the parameter.

`class ProcExample
def pass_in_block(&action)
  @stored_proc = action
end
def use_proc(parameter)
 @stored_proc.call(parameter)
end
end

eg = ProcExample.new
eg.pass_in_block { |params| puts "The parameter is #{param} }
eg.use_proc(99)

#=> The parameter is 99`

Lambda:

Other way of storing a block as an object.

`bo = lambda { |param| puts "this is a #{param}"}
bo.call 99
this is a 99`

`lambda { |param| ... }` can be `-> params { ... }`
