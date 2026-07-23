# 📘 NumPy N-Dimensional — Exploring Arrays, Linear Algebra & Image Manipulation

This project is a hands-on exploration of **NumPy**, **Matplotlib**, and **Pillow**, focusing on how numerical arrays (ndarrays) can be used for mathematical operations, data manipulation, and image processing.  
It includes progressive challenges that build intuition around vectors, matrices, tensors, broadcasting, linear algebra, and treating images as multidimensional arrays.

---

## 🚀 Project Overview

The goal of this project is to understand:

- How NumPy’s `ndarray` works  
- How to manipulate 1D, 2D, and N-dimensional arrays  
- How slicing, indexing, and reshaping operate  
- How to generate arrays using NumPy utilities  
- How to perform vector and matrix operations  
- How broadcasting works  
- How images can be loaded and transformed using NumPy  
- How to visualize data and images with Matplotlib  

This repository serves as a practical guide for anyone learning numerical computing or preparing for data science, machine learning, or computer vision work.

---

# 🧠 1. Understanding NumPy’s ndarray

NumPy’s `ndarray` is a powerful, efficient data structure for numerical computation.

### ✔️ 1D Arrays (Vectors)

```python
my_array = np.array([1.1, 9.2, 8.1, 4.7])
my_array.shape
my_array.ndim
my_array[2]
```

### ✔️ 2D Arrays (Matrices)

```python
array_2d = np.array([[1, 2, 3, 9], [5, 6, 7, 8]])
array_2d.ndim
array_2d.shape
```

### ✔️ N-Dimensional Arrays (Tensors)

```python
mystery_array = np.array([
    [[0,1,2,3],[4,5,6,7]],
    [[7,86,6,98],[5,1,0,4]],
    [[5,36,32,48],[97,0,27,18]]
])
```

Examples include:

- Accessing a single value  
- Extracting a vector  
- Extracting a matrix slice  

---

# 🧩 2. NumPy Mini-Challenges

A series of exercises designed to build fluency with NumPy:

### ✔️ Creating arrays with `arange()`
### ✔️ Slicing and indexing
### ✔️ Reversing arrays
### ✔️ Finding non-zero indices
### ✔️ Generating random tensors
### ✔️ Creating evenly spaced values with `linspace()`
### ✔️ Plotting with Matplotlib
### ✔️ Creating random RGB noise images

These challenges reinforce essential NumPy operations.

---

# 🧮 3. Linear Algebra with NumPy

The project demonstrates:

### ✔️ Vector addition vs Python list concatenation  
### ✔️ Broadcasting with scalars  
### ✔️ Matrix multiplication using `@` and `.matmul()`  

Example:

```python
c = a1 @ b1
```

This produces a 4×3 matrix based on the shapes of the inputs.

---

# 🖼️ 4. Manipulating Images as ndarrays

Images are loaded using Pillow and converted into NumPy arrays:

```python
img = np.array(Image.open("data/yummy_macarons.jpg"))
```

### ✔️ Inspecting image properties

- `dtype` → usually `uint8`
- `shape` → (height, width, channels)
- `ndim` → 3
- Resolution → width × height

---

## 🎨 Converting an Image to Grayscale

Steps:

1. Normalize pixel values to sRGB (0–1)  
2. Apply luminance weights  
3. Collapse RGB channels  
4. Display with Matplotlib  

```python
img_srgb = img / 255
grey_vals = np.array([0.2126, 0.7152, 0.0722])
img_gray = (img_srgb * grey_vals).sum(axis=2)
plt.imshow(img_gray, cmap="gray")
```

---

## 🔧 Image Transformations

### ✔️ Flip grayscale image vertically

```python
img_gray_flipped = img_gray[::-1]
```

### ✔️ Rotate color image

```python
img_rotated = np.rot90(img, k=-1)
```

### ✔️ Invert (solarize) image colors

```python
img_inverted = 255 - img
```

These operations demonstrate how simple NumPy slicing and arithmetic can produce meaningful visual transformations.

---

# 📎 Conclusion

This project provides a comprehensive introduction to:

- Working with multidimensional arrays  
- Performing mathematical operations with NumPy  
- Visualizing data with Matplotlib  
- Treating images as numerical data  
- Applying transformations using pure array operations  

It is an excellent foundation for further study in:

- Data science  
- Machine learning  
- Deep learning  
- Computer vision  
- Scientific computing
