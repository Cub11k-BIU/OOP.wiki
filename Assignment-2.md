# Vectors
In this assignment you will implement DirectedLineSegment and Vector classes and learn about a practical application of vector calculus.

## Part 0: `DirectedLineSegment`
In this part, we will implement class `DirectedLineSegment`. This class will represent a **directed** line segment on a 2D plane, starting at one point and ending at another. This class is fairly similar to the previous `LineSegment` so it should use it!
- Think about why not extend `LineSegment`? Can we incorporate it in some other way to not duplicate the code?

Each directed line segment should have the following properties(fields):
- Point `start`
- Point `end`

And the following methods:
- `Point getStart()` - return point `start`
- `Point getEnd()` - return point `end`
- `void setStart(Point start)` - assign point `start`
- `void setEnd(Point end)` - assign point `end`
- `double length()` - return the length of this line segment
- `Point middle()` - return the middle point of this line segment
- `boolean isEqual(DirectedLineSegment other)` - return `true` if `this` has the same start and end as `other`. Direction matters!
- `DirectedLineSegment inverse()` - return the inverse of `this`, e.g. swap `start` and `end`
- `LineSegment toLineSegment()` - return the line segment of `this`, direction does not matter.
  - This method is very important, as it provides a way to treat `DirectedLineSegment` object as a `LineSegment`, to create a `LineSegment` from `DirectedLineSegment` without creating a circular dependency.
```java
/**
 * Class DirectedLineSegment.
 */
class DirectedLineSegment {

	/**
	 * Constructor.
	 */
	public DirectedLineSegment(Point start, Point end) {
		// ...
	}

	/**
	 * Getter for start point.
	 */
	public Point getStart() {
		// ...
	}

	/**
	 * Getter for end point.
	 */
	public Point getEnd() {
		// ...
	}

    /**
	 * Setter for start point.
	 */
	public void setStart(Point start) {
		// ...
	}

	/**
	 * Setter for end point.
	 */
	public void setEnd(Point end) {
		// ...
	}

	/**
	 * Return the length of this line segment.
	 */
	public double length() {
		// ...
	}

	/**
	 * Return the middle point of this line segment.
	 */
	public Point middle() {
		// ...
	}

	/**
	 * Return `true` if `this` has the same start and end as `other`. Direction matters.
	 */
	public boolean isEqual(DirectedLineSegment other) {
		// ...
	}

	/**
	 * Return the inverse of `this`, e.g. swap `start` and `end`.
	 */
	public DirectedLineSegment inverse() {
		// ...
	}

  /**
   * Return the line segment of `this`, direction does not matter.
   */
  public LineSegment toLineSegment() {
    // ...
  }
}
```
## Part 1: `Vector`
[Must read](https://math.libretexts.org/Bookshelves/Calculus/Supplemental_Modules_(Calculus)/Vector_Calculus/1%3A_Vector_Basics/1.1%3A_Vectors)

In this part, we will implement class `Vector`. This class will represent a vector on a 2D plane (an equivalence class, not a single directed line segment).

Each vector should have the following properties(fields):
- Think on how we can best store the vector
    - Using coordinates?
    - Using direction(angle) and length?
    - Using smth else?

And the following methods:
- `double getX()` - return the `x` coordinate of this vector
- `double getY()` - return the `y` coordinate of this vector
- `double getLength()` - return the length of this vector
- `double getDirection()` - return the direction of this vector represented as a signed angle in radians(not degrees) between this vector and positive axis X. Note that the absolute value of this angle will never exceed the value of $\pi$.

<img width="640" height="601" alt="unit-circle" src="https://github.com/user-attachments/assets/a23fc909-cc3c-4510-ba38-d0d041cb4e82" />

- `void setX(double x)` - assign the `x` coordinate of this vector
- `void setY(double y)` - assign the `y` coordinate of this vector
- `void setLength(double length)` - assign the length of this vector, don't forget to preserve the direction!
- `void setDirection(double direction)` - assign the direction of this vector, don't forget to preserve the length!
- `Point coordinates()` - return the coordinates representation of this vector
- `boolean isEqual(Vector other)` - return `true` if `this` represents the same equivalence class as `other`
- `Vector add(Vector other)` - return the vector sum of `this` and `other`
- `static Vector sum(Vector first, Vector second)` - return the vector sum of `first` and `second`
- `Vector scale(double scalar)` - return the scaled version of `this`, e.g. multiply `this` by `scalar`
- `double crossProduct(Vector other)` - return the [cross product](https://www.mathsisfun.com/algebra/vectors-cross-product.html) between `this` and `other`
- `double dotProduct(Vector other)` - return the [dot product](https://www.mathsisfun.com/algebra/vectors-dot-product.html) between `this` and `other`
```java
/**
 * Class Vector.
 */
class Vector {

	/**
	 * Constructor.
	 */
	public Vector(double x, double y) {
		// ...
	}

	/**
	 * Return the `x` coordinate of this vector.
	 */
	public double getX() {
		// ...
	}

	/**
	 * Return the `y` coordinate of this vector.
	 */
	public double getY() {
		// ...
	}

    /**
	 * Return the length of this vector.
	 */
	public double getLength() {
		// ...
	}

    /**
	 * Return the direction of this vector represented as a signed angle in radians(not degrees) between this vector and positive axis X.
	 */
	public double getDirection() {
		// ...
	}

    /**
	 * Assign the `x` coordinate of this vector.
	 */
	public void setX(double x) {
		// ...
	}

    /**
	 * Assign the `y` coordinate of this vector.
	 */
	public void setY(double y) {
		// ...
	}

    /**
	 * Assign the length of this vector, don't forget to preserve the direction.
	 */
	public void setLength(double length) {
		// ...
	}

    /**
	 * Assign the direction of this vector, don't forget to preserve the length.
	 */
	public void setDirection(double direction) {
		// ...
	}

    /**
     * Return the coordinates representation of this vector.
     */
    public Point coordinates() {
        // ...
    }

	/**
	 * Return `true` if `this` represents the same equivalence class as `other`.
	 */
	public boolean isEqual(Vector other) {
		// ...
	}

	/**
	 * Return the vector sum of `this` and `other`.
	 */
	public Vector add(Vector other) {
		// ...
	}

    /**
	 * Return the vector sum of `first` and `second`.
	 */
	public static Vector sum(Vector first, Vector second) {
		// ...
	}

    /**
	 * Return the scaled version of `this`, e.g. multiply `this` by `scalar`.
	 */
	public Vector scale(double scalar) {
		// ...
	}

    /**
	 * Return the [cross product](https://www.mathsisfun.com/algebra/vectors-cross-product.html) between `this` and `other`.
	 */
	public double crossProduct(Vector other) {
		// ...
	}

    /**
	 * Return the [dot product](https://www.mathsisfun.com/algebra/vectors-dot-product.html) between `this` and `other`.
	 */
	public double dotProduct(Vector other) {
		// ...
	}
}
```
## Part 2: Intersections
Determine whether two line segments intersect.
And if they do, return the intersection segment.

In order to solve this problem, we will employ vector calculus.

Let us represent these line segments as directed line segments and then as vectors.

`L1 -> Point p1, Point p2 -> Vector p(0, p1), Vector r(p1, p2)`

`L2 -> Point q1, Point q2 -> Vector q(0, q1), Vector s(q1, q2)`

$$
\displaylines{
p_{2} = p + r \\
q_{2} = q + s \\
\text{If two line segments intersect, there must exist a point} \\
\text{that belongs to both of them} \\
\text{We can write such a point as } \exists t, u \in [0, 1]: p + tr = q + us \\
}
$$

<img width="422" height="374" alt="generic-intersection" src="https://github.com/user-attachments/assets/1015d7d6-8c12-4e05-af1b-29b035a828a7" />

$$
\displaylines{
\text{Let us now use vector calculus to calculate } t \text{ and } u: \\
p + tr = q + us \implies (p + tr) \times s = (q + us) \times s \\
\implies p \times s + t(r \times s) = q \times s + u(\underbrace{ s \times s }_{  = 0 }) = q \times s \\
\implies t(r \times s) = (q - p) \times s \implies \boxed{ t = \frac{(q-p) \times s}{r \times s} } \\
\\
\\
p + tr = q + us \implies (p + tr) \times r = (q + us) \times r \\
\implies p \times r = p \times r + t(\underbrace{ r \times r }_{ = 0 }) = q \times r + u(s \times r) \\
\implies u(s \times r) = (p - q) \times r \implies \boxed{ u = \frac{(p-q) \times r}{\underbrace{ s \times r }_{ = - r \times s }} = \frac{(q-p) \times r}{r \times s} } \\
}
$$

$$
\displaylines{
\text{All that is left is to check if } t \text{ and } u \text{ are both inside } [0, 1], \text{right?} \\
\text{Not exactly! We still have a couple of edge cases to go over!} \\
\\
\text{Let's consider a case where } r \times s = 0, \\
\text{meaning that } r \text{ and } s \text{ are parallel, so are the segments} \\
\\
\text{If } (q - p) \times r = 0 \text{ then segments are not only parallel but collinear,} \\
\text{meaning that they belong to the same line} \\
\text{And we can start looking for intersection point(s)} \\
\text{- segments are either disjoint, touching at one of the endpoints,} \\
\text{or have an overlap} \\
\text{If } (q - p) \times r \neq 0 \text{ then segments are only parallel, not collinear,} \\
\text{and there is no intersection} \\
}
$$

<img width="431" height="416" alt="collinear" src="https://github.com/user-attachments/assets/d8d27de6-e99b-442d-9588-bbfaecbad68a" /> <img width="394" height="416" alt="parallel" src="https://github.com/user-attachments/assets/06c22890-1bab-4a8c-b0ae-063ff38d729a" />

$$
\displaylines{
\text{Let's take a look at the collinear case} \\
\text{How do we find the actual intersection?} \\
\text{We'll use our initial points and some vector calculus} \\
\text{First, we can safely assume all four points to be on the same line} \\
\text{Let's represent all of them as a scalar along vector } r: \\
D(p_{1}) = 0 \\
D(p_{2}) = 1 \\
D(q_{1}) = \text{???} \\
D(q_{2}) = \text{???} \\
\text{Let us rewrite all points as a vector starting from $p$: } \left\\{\begin{array}{}
p_{1} = & p - p \\
p_{2} = & p + r - p \\
q_{1} = & q - p \\
q_{2} = & q + s - p \\
\end{array}\right. \\
\text{In order to calculate the scalar along vector } r \text{ we will use dot product!} \\
\begin{array}{}
D(p_{1}) = & (p - p) \cdot r = 0 \cdot r = 0 \\
D(p_{2}) = & (p + r - p) \cdot r = r \cdot r \\
D(q_{1}) = & (q - p) \cdot r \\
D(q_{2}) = & (q + s - p) \cdot r \\
\end{array} \\
\text{Note that } D(p_{2}) \text{ is not always equal to } 1 \text{ in this calculation} \\
\\
\text{This means that we should adjust our results} \\
\text{to get the actual scalar along vector } r: \\
\begin{array}{}
D(p_{1}) = & (p - p) \cdot r = 0 \cdot r = \frac{0}{r \cdot r } = 0 \\
D(p_{2}) = & (p + r - p) \cdot r = \frac{r \cdot r}{r \cdot r} = 1 \\
D(q_{1}) = & \frac{(q - p) \cdot r}{r \cdot r} \\
D(q_{2}) = & \frac{(q + s - p) \cdot r}{r \cdot r} \\
\end{array} \\
}
$$
$$
\displaylines{
\text{If } D(q_{1}) > D(q_{2}) \text{ we should swap them,} \\
\text{effectively using an inverse of second line segment} \\
\text{Intersection segment is then calculated as:} \\
t_{\text{start}} = \max(D(p_{1}), D(q_{1})) \\
t_{\text{end}} = \min(D(p_{2}), D(q_{2})) \\
\text{If } t_{\text{start}} > t_{\text{end}} \text{ then there is no intersection} \\
\text{Otherwise } \left\\{\begin{array}{}
\text{start} = & p + t_{\text{start}}r \\
\text{end} = & p + t_{\text{end}}r \\
\end{array}\right.
}
$$

Add the following methods to your `LineSegment` class from Assignment 1:
- `boolean intersectsWith(LineSegment other)` - return `true` if `this` intersects with `other`
- `LineSegment intersectionSegment(LineSegment other)` - return the intersection segment between `this` and `other`, or `null` if they do not intersect

## Part 3: Combining everything
- Create and test all directed line segment methods
- Create and test all vector methods
- Create a vector from one Point (end)
- Create a vector from two Points (start, end)
- Create a vector from one directed line segment (line)
