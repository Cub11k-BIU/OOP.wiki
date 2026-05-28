# Vectors
In this assignment you will implement DirectedLineSegment and Vector classes and learn about vector calculus.

## Part 0: `DirectedLineSegment`
In this part, we will implement class `DirectedLineSegment`. This class will represent a **directed** line segment on a 2D plane, starting at one point and ending at another. This class is fairly similar to the previous `LineSegment` so it should use it!
- Think about why not extend `LineSegment`? Can we incorporate it in some other way to not duplicate the code?

Each directed line segment should have the following properties(fields):
- Point `start`
- Point `end`

And the following methods:
- `Point getStart()` - return a **copy** of point `start`
- `Point getEnd()` - return a **copy** of point `end`
- `void setStart(Point start)` - store a **copy** of point `start`
- `void setEnd(Point end)` - store a **copy** of point `end`
- `double length()` - return the length of this line segment
- `Point middle()` - return the middle point of this line segment
- `boolean isEqual(DirectedLineSegment other)` - return `true` if `this` has the same start and end as `other`. Direction matters!
- `DirectedLineSegment inverse()` - return the inverse of `this`, e.g. swap `start` and `end`
- `LineSegment toLineSegment()` - return the line segment of `this`, direction does not matter.
  - This method is very important, as it provides a way to treat `DirectedLineSegment` object as a `LineSegment`, to create a `LineSegment` from `DirectedLineSegment` without creating a circular dependency.

> **Encapsulation — important.** As with `LineSegment`, `Point` is mutable, so a `DirectedLineSegment` must not leak its internal points. The constructor and setters must store **copies** of the points they receive, and the getters must return **copies** of `start`/`end`, so the segment's endpoints can only change through its own setters — never through a reference held by outside code.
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

**Edge case — the zero vector:** A vector of length 0 (e.g. `new Vector(0, 0)`) has no meaningful direction. By convention, `getLength()` returns `0` and `getDirection()` returns `0` for it. The direction-preserving setters (`setLength()` and `setDirection()`) are **undefined** on the zero vector — there is no direction to preserve — and will not be tested against it. `isEqual()` still behaves normally (the zero vector equals itself). Keep this case in mind when choosing how to store your vector.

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
## Part 2: Combining everything
- Create and test all directed line segment methods
- Create and test all vector methods
- Create a vector from one Point (end)
- Create a vector from two Points (start, end)
- Create a vector from one directed line segment (line)
