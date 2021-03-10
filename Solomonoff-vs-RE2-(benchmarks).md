Solomonoff has been extensively benchmarked against several other regular expression engines.
RE2 library developed by Google is one of the most famous implementations that use automata.
Another library developed by Google is [OpenFST](http://www.openfst.org/twiki/bin/view/FST/WebHome) and [Thrax](http://www.openfst.org/twiki/bin/view/GRM/Thrax) but unlike RE2, it uses transducers instead of
acceptors.
Solomonoff performs significantly better that both of them. This page is dedicated to benchmarking
performance of submatching against RE2 and other alternatives. Another page is dedicated to [comparing Solomonoff
and Thrax](./Solomonoff-vs-Thrax-benchmarks-(large-dictionary)).

### Existing benchmarks

The benchmarks presented here are based on

[http://lh3lh3.users.sourceforge.net/reb.shtml](http://lh3lh3.users.sourceforge.net/reb.shtml)

Below is copy of their results (to preserve data in case the above url ever breaks in the future)

<table>
   <tbody>
      <tr>
         <th>Library/program</th>
         <th>Algo</th>
         <th>UTF-8</th>
         <th>Perl</th>
         <th>Light</th>
         <th>POSIX</th>
         <th>URI</th>
         <th>Email</th>
         <th>Date</th>
         <th>Sum3</th>
         <th>URI|Email</th>
      </tr>
      <tr>
         <th><a href="http://www.boost.org/doc/libs/1_43_0/libs/regex/doc/html/index.html">boost::regex</a> (1.42)</th>
         <td>BT</td>
         <td id="tbun">?</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td id="tbno">No</td>
         <td>5.44</td>
         <td>1.82</td>
         <td>1.15</td>
         <td>8.41</td>
         <td>9.84</td>
      </tr>
      <tr>
         <th><a href="http://www.boost.org/doc/libs/1_38_0/doc/html/xpressive.html">boost::xpressive</a>
            (1.42)
         </th>
         <td>?</td>
         <td id="tbun">?</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td id="tbno">No</td>
         <td>3.72</td>
         <td>1.51</td>
         <td>1.22</td>
         <td>6.45</td>
         <td>7.80</td>
      </tr>
      <tr>
         <th><a href="http://library.gnome.org/devel/glib/stable/glib-Perl-compatible-regular-expressions.html">Glib</a> (2.24.1)</th>
         <td>?</td>
         <td id="tbun">?</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td id="tbno">No</td>
         <td>1.08</td>
         <td>0.84</td>
         <td>0.79</td>
         <td>2.35</td>
         <td>18.02</td>
      </tr>
      <tr>
         <th><a href="http://www.geocities.jp/kosako3/oniguruma/">onig-posix</a> (5.9.2)</th>
         <td>BT</td>
         <td id="tbyes">Yes</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td id="tbyes">Yes</td>
         <td><u><b>0.34</b></u></td>
         <td>0.44</td>
         <td><u><b>0.41</b></u></td>
         <td><u><b>1.19</b></u></td>
         <td>10.89</td>
      </tr>
      <tr>
         <th><a href="http://www.pcre.org/">PCRE-posix</a> (8.10)</th>
         <td>BT</td>
         <td id="tbyes">Yes</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td id="tbyes">Yes</td>
         <td>0.67</td>
         <td><u><b>0.39</b></u></td>
         <td>0.54</td>
         <td>1.60</td>
         <td>13.48</td>
      </tr>
      <tr>
         <th><a href="http://code.google.com/p/re2/">RE2</a> (2010-07-19)</th>
         <td>FSA</td>
         <td id="tbyes">Yes</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td id="tbno">No</td>
         <td>0.57</td>
         <td>0.56</td>
         <td>0.55</td>
         <td>1.68</td>
         <td><b>0.58</b></td>
      </tr>
      <tr>
         <th>Regex (Mac, 10.6.4)</th>
         <td>?</td>
         <td id="tbun">?</td>
         <td id="tbno">No</td>
         <td id="tbno">No</td>
         <td id="tbyes">Yes</td>
         <td>1.18</td>
         <td>0.54</td>
         <td>1.28</td>
         <td>3.00</td>
         <td>19.66</td>
      </tr>
      <tr>
         <th>Regex (NCBI,
            ?)
         </th>
         <td>BT</td>
         <td id="tbno">No</td>
         <td id="tbno">No</td>
         <td id="tbyes">Yes</td>
         <td id="tbyes">Yes</td>
         <td>7.21</td>
         <td>9.83</td>
         <td>3.45</td>
         <td>20.49</td>
         <td>22.35</td>
      </tr>
      <tr>
         <th><a href="http://swtch.com/plan9port/unix/">regexp9</a> (20100715)</th>
         <td>FSA</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td id="tbyes">Yes</td>
         <td id="tbpar">Similar</td>
         <td>1.90</td>
         <td>2.12</td>
         <td>0.95</td>
         <td>4.97</td>
         <td>4.55</td>
      </tr>
      <tr>
         <th><a href="http://www.tcl.tk/">Tcl</a> (8.5)</th>
         <td>?</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td id="tbno">No</td>
         <td id="tbpar">Similar</td>
         <td>2.17</td>
         <td>1.73</td>
         <td>1.52</td>
         <td>5.42</td>
         <td>3.66</td>
      </tr>
      <tr>
         <th><a href="http://laurikari.net/tre/">TRE</a> (0.8.0)</th>
         <td>FSA</td>
         <td id="tbun">?</td>
         <td id="tbno">No</td>
         <td id="tbno">No</td>
         <td id="tbpar">Similar</td>
         <td>4.34</td>
         <td>2.42</td>
         <td>1.73</td>
         <td>8.49</td>
         <td>8.57</td>
      </tr>
      <tr>
         <th><a href="http://tiny-rex.sourceforge.net/">T-Rex</a> (1.0)</th>
         <td>?</td>
         <td id="tbno">No</td>
         <td id="tbno">No</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td>4.39</td>
         <td>6.45</td>
         <td>2.45</td>
         <td>13.29</td>
         <td>9.35</td>
      </tr>
      <tr>
         <th><a href="http://www.opensource.apple.com/source/grep/grep-28/">egrep</a> (GNU, 2.5.1)</th>
         <td>?</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td id="tbun">NA</td>
         <td id="tbun">NA</td>
         <td>0.07</td>
         <td>0.08</td>
         <td>0.10</td>
         <td>0.25</td>
         <td>0.16</td>
      </tr>
      <tr>
         <th>gawk (3.1.8)</th>
         <td>?</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td id="tbun">NA</td>
         <td id="tbun">NA</td>
         <td>1.43</td>
         <td>1.40</td>
         <td>1.38</td>
         <td>4.21</td>
         <td>1.43</td>
      </tr>
      <tr>
         <th>Javascript V8 (2.3.1)</th>
         <td>?</td>
         <td id="tbun">?</td>
         <td id="tbun">?</td>
         <td id="tbun">NA</td>
         <td id="tbun">NA</td>
         <td>2.30</td>
         <td>2.57</td>
         <td>1.17</td>
         <td>6.04</td>
         <td>3.70</td>
      </tr>
      <tr>
         <th><a href="http://www.opensource.apple.com/source/awk/awk-15/">nawk</a>
            (20070501)
         </th>
         <td>FSA</td>
         <td id="tbno">No</td>
         <td id="tbno">No</td>
         <td id="tbun">NA</td>
         <td id="tbun">NA</td>
         <td>1.40</td>
         <td>1.40</td>
         <td>1.40</td>
         <td>4.20</td>
         <td>1.40</td>
      </tr>
      <tr>
         <th>Perl (5.8.9)</th>
         <td>BT</td>
         <td id="tbyes">Yes</td>
         <td id="tbyes">Yes</td>
         <td id="tbun">NA</td>
         <td id="tbun">NA</td>
         <td>0.63</td>
         <td>0.59</td>
         <td>0.52</td>
         <td>1.74</td>
         <td>10.61</td>
      </tr>
      <tr>
         <th>Python (2.6.1)</th>
         <td>?</td>
         <td id="tbyes">Yes</td>
         <td id="tbno">No</td>
         <td id="tbun">NA</td>
         <td id="tbun">NA</td>
         <td>6.37</td>
         <td>10.19</td>
         <td>2.18</td>
         <td>18.74</td>
         <td>16.03</td>
      </tr>
   </tbody>
</table>

- Column `Algo` indicates the algorithm for regex. `BT`=backtracking, and `FSA`=finite state machine.
- Column `UTF-8` indicates if the library explicitly supports UTF-8 encoding. See also the Unicode section on wiki.
- Column `Perl` denotes if the library supports advanced perl-compatible syntax, such as word boundaries and back reference.
- Column `Light` shows whether the library is implemented in two files: a header and a source file. Such two-file libraries can be easily included in a 3rd-party program at the source-code level, which makes the 3rd-party program less dependent on external APIs.
- Column `URI`, `Email` and `Date` give the CPU seconds for finding all matching lines given the three regular expressions below, respectively. Column `Sum3` gives the sum of CPU seconds for `URI`, `Email` and `Date`.
    - URI (protocol://server/path): `([a-zA-Z][a-zA-Z0-9]*)://([^ /]+)(/[^ ]*)?`
    - Email (name@server): `([^ @]+)@([^ @]+)`
    - Date (month/day/year): `([0-9][0-9]?)/([0-9][0-9]?)/([0-9][0-9]([0-9][0-9])?)`
    - URI|Email: `([a-zA-Z][a-zA-Z0-9]*)://([^ /]+)(/[^ ]*)?|([^ @]+)@([^ @]+)`
- T-Rex gives additional matching lines for `URI', which is incorrect.

All the benchmark programs or scripts are available at this page. The following table shows the performance on a 64-bit Macbook Pro clocked at 2.53GHz with Mac OS X 10.6.4 and gcc-4.2.1 installed.

### Solomonoff benchmarks

Solomonoff was benchmarked on the same data using a machine with the same specs.
Here is how the prior regular expressions have been translated

- URI: `( . | 1{ identity![[a-zA-Z] [a-zA-Z0-9]1* '://' <[1-31 33-46 48-1024]>1+('/'<[1-31 33-1024]>1*)2?] } 1)*`
- Email:

Results:

- URI: `0.221` seconds (`0.034` seconds consumed by I/O, `0.187` spent in the submatch extraction routine)
- Email: `0.221` seconds (`0.034` seconds consumed by I/O, `0.187` spent in the submatch extraction routine)

