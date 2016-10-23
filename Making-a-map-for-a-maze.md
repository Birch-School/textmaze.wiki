###Consider a simple maze with only a single path, and no side halls or rooms.  

It can be represented by a one dimensional structure such as a tuple.
     `rooms = ('kitchen', 'hall', 'bedroom')`

A dictionary can be used if you want to store descriptions.
     `rooms = {'kitchen': 'The walls are painted white', 'hall': 'The light is not working', ... and so on}`

### More complicated mazes can be coded using more complicated data structures, such as a list of lists
`rooms = [ [0,0][0,1][0,2][1,0][1,1][1,2] ]`  
Each inside list is a room in a 2 row, 3 column grid.  The first number is the row, the 2nd the column.

### We can use a dictionary to key it to a room name.
    `rooms = { 'kitchen': [0,0], 'hall':[0,1], 'bedroom':[0,2]
                'patio :  [1,0]   'path:[1,1], 'forest' :[1,1] }` 

### For a final step, we can add some more information to each room
`rooms = { 'kitchen':[0,0, 'The walls are painted white','flashlight'], 'hall':[0,1,'The light is not working','key'] }`


