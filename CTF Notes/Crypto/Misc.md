
#### Mobius Transformation
Reading:
- https://math.libretexts.org/Bookshelves/Geometry/Geometry_with_an_Introduction_to_Cosmic_Topology_(Hitchman)/03%3A_Transformations/3.04%3A_Mobius_Transformations

The transformation is usually done over the complex numbers, but we can also apply it to a finite field.

It is defined as:
$$T(z) = \frac{az + b}{cz+d}$$

When $ad - bc \neq 0$.

The inverse function is:
$$T^{-1}(z) = \frac{-dz + b}{cz - a} $$

To apply the transformation/inverse it multiple times, we can treat $a, b, c, d$ as the elements of a 2 x 2 matrix. Then, exponentiating the matrix $n$ times for the number of times we want to apply the transformation. Use the new $a, b, c, d$ in the mobius transformation or inverse.

Example code:
```python
p = 176158282986746982240266723315539113194265645059289946167508170177003284015952246598622309007383783776431677319511900896550770656954421845455806488352793716430680038822335053544732829075484400828106842292496259374352682656329951651195556343598920389869481201735312755104126688354313796523263368135288804198807

target = 156068260753162326389131601053013379068481891260689073819373386976988711198991229988977057135239333025127264023815862892705566458896325300327267083685162030794665611354092408411934601042942303873251991350025956054000540414510537241391337611736612951252775259439088010202728989041330968193636085468063887251970

phi_p = p - 1

gf = GF(p)

a, b, c, d = 1, 3, 3, 7

mat = Matrix(gf, [
	[a, b],
	[c, d]
]) ** pow(2, 2 ** 1337, phi_p)

a_inv = mat[0][0]
b_inv = mat[0][1]
c_inv = mat[1][0]
d_inv = mat[1][1]

  

def mobius_inverse(z):
	return (-d_inv * z + b_inv)/(c_inv * z - a_inv)

  

def mobius(z):
	return (a * z + b) / (c * z + d)
```