# Welcome to the math-evaluator wiki!

The math-evaluator is a API to math calculate!

## RESTful API
You can calculate by RESTful API like this example:

My expression is: 2 + 3

My URL will be: GET [https://math-evaluator.herokuapp.com/me?f=2+%2B+3](https://math-evaluator.herokuapp.com/me?f=2+%2B+3)

**Notes:** The expression was encoding to URL Encode. Use `encodeURIComponent('expression')` to encode. See the example:

      var url = host+'/me?f='+encodeURIComponent('2 + 3');

## To calculate

List of operators and functions available!
 
* [Basic operators](Basics-operators)
* [Trigonometric functions](Trigonometric-functions)