# EXP-11-Implementation-of-the-Huffman-Coding-algorithm

Huffman-Coding

Aim

To implement Huffman coding to compress the data using Python.

Software Required

Anaconda - Python 3.7

Algorithm:

Step1:

Import the required libraries for implementing Huffman Coding.

Step2:

Calculate the frequency of each character in the input data.

Step3:

Create Huffman tree nodes based on the character frequencies and combine the nodes with the lowest frequencies.

Step4:

Assign binary codes (0 and 1) to each character by traversing the Huffman tree.

Step5:

Encode the input data using the generated Huffman codes and display the compressed data.

Developed by:MOHANA K.V.S.L

Reg no:212224240093

Program:
# Get the input String
```
input_string = "Mohana K.V.S.L"

```

# Create tree nodes

```
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1
```

# Main function to implement huffman coding
```
nodes = [[char, freq] for char, freq in frequency.items()]
while len(nodes) > 1:
    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]
```

# Calculate frequency of occurrence

```
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  # If it's a leaf node
        huffman_codes[tree[0]] = code
    else:  # If it's an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)
```
# Print the characters and its huffmancode

```
print("Character | Huffman Code")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")
```

Output:

<img width="363" height="437" alt="image" src="https://github.com/user-attachments/assets/0ea37e07-6c1c-439c-8337-658becc5da1f" />







Result

Thus the huffman coding was implemented to compress the data using python programming.
