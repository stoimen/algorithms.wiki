## Overview

I wrote about [binary search](http://www.stoimen.com/blog/2011/12/26/computer-algorithms-binary-search/ "Computer Algorithms: Binary Search") in my previous post, which is indeed one very fast searching algorithm, but in some cases we can achieve even faster results. Such an algorithm is the “interpolation search” - perhaps the most interesting of all searching algorithms. However we shouldn’t forget that the data must follow some limitations. In first place the array must be sorted. Also we must know the bounds of the interval. Why is that? Well, this algorithm tries to follow the way we search a name in a phone book, or a word in the dictionary. We, humans, know in advance that in case the name we’re searching starts with a "B", like "Bond" for instance, we should start searching near the beginning of the phone book. Thus if we're searching the word “algorithm” in the dictionary, you know that it should be placed somewhere at the beginning. This is because we know the order of the letters, we know the interval (a-z), and somehow we intuitively know that the words are dispersed equally. These facts are enough to realize that the binary search can be a bad choice. Indeed the binary search algorithm divides the list in two equal sub-lists, which is useless if we know in advance that the searched item is somewhere in the beginning or the end of the list. Yes, we can use also [jump search](http://www.stoimen.com/blog/2011/12/12/computer-algorithms-jump-search/ "Computer Algorithms: Jump Search") if the item is at the beginning, but not if it is at the end, in that case this algorithm is not so effective. So the interpolation search is based on some simple facts. The binary search divides the interval on two equal sub-lists, as shown on the image bellow. ][![Binary search basic approach](http://www.stoimen.com/blog/wp-content/uploads/2012/01/InterpolationSearchfig.1.png "Interpolation Search fig. 1")](http://www.stoimen.com/blog/wp-content/uploads/2012/01/InterpolationSearchfig.1.png) What will happen if we don't use the constant ½, but another more accurate constant "C", that can lead us closer to the searched item. [![Interpolation search](http://www.stoimen.com/blog/wp-content/uploads/2012/01/InterpolationSearchfig.2.png "Interpolation Search fig. 2")](http://www.stoimen.com/blog/wp-content/uploads/2012/01/InterpolationSearchfig.2.png)  The question is how to find this value? Well, we know bounds of the interval and looking closer to the image above we can define the following formula.

    C = (x-L)/(R-L)

Now we can be sure that we're closer to the searched value.

## Implementation

Here's an implementation of interpolation search in PHP.


    $list = array(201, 209, 232, 233, 332, 399, 400);
    $x = 332;

    function interpolation_search($list, $x)
    {
    	$l = 0;
    	$r = count($list) - 1;

    	while ($l <= $r) {
    		if ($list[$l] == $list[$r]) {
    			if ($list[$l] == $x) {
    				return $l;
    			} else {
    				// not found
    				return -1;
    			}
    		}

    		$k = ($x - $list[$l])/($list[$r] - $list[$l]);

    		// not found
    		if ($k < 0 || $k > 1) {
    			return -1;
    		}

    		$mid = round($l + $k*($r - $l));

    		if ($x < $list[$mid]) {
    			$r = $mid - 1;
    		} else if ($x > $list[$mid]) {
    			$l = $mid + 1;
    		} else {
    			// success!
    			return $mid;
    		}

    		// not found
    		return -1;
    	}
    }

    echo interpolation_search($list, $x);


## Complexity

The complexity of this algorithm is log<sub>2</sub>(log<sub>2</sub>(n)) + 1\. While I wont cover its proof, I’ll say that this is very slowly growing function as you can see on the following chart. [![log(n) compared to log(log(n))](http://www.stoimen.com/blog/wp-content/uploads/2012/01/logntologlogn.png "log(n) compared to log(log(n))")](http://www.stoimen.com/blog/wp-content/uploads/2012/01/logntologlogn.png) Indeed when the values are equally dispersed into the interval this search algorithm can be extremely useful - way faster than the binary search. As you can see log<sub>2</sub>(log<sub>2</sub>(100 M)) ≈ 4.73 !!!

## Application

As I said already this algorithm is extremely interesting and very appropriate in many use cases. Here’s an example where interpolation search can be used. Let’s say there’s an array with user data, sorted by their year of birth. We know in advance that all users are born in the 80’s. In this case sequential or even binary search can be slower than interpolation search.

    $list = array(
    	0 => array('year' => 1980, 'name' => 'John Smith', 'username' => 'John'),
    	1 => array('year' => 1980, ...),
    	...
    	10394 => array('year' => 1981, 'name' => 'Tomas M.', ...),
    	...
    	348489 => array('year' => '1985', 'name' => 'James Bond', ...),
    	...
    	2808008 => array('year' => '1990', 'name' => 'W.A. Mozart', ...)
    );

Now if we search for somebody born in 1981 a good approach is to use interpolation search.