I have noticed that I tend to forget the key things of ECL (just because it is new to me...at this point of time I am too much into python). For example this afternoon I forgot how to make a horizontal slice of a DATASET. 


This page has primarily all the information that I have gather during my internship (Summer 2015) with help of my wonderful mentors (Timothy Humphrey, Dan Camper and Arjuna Chala).


# Prerequisites:

All the code that we discuss would have common RECORD structure and DATASET. 

```
DataRec := RECORD
    UNSIGNED    id;
    STRING1     a;
    STRING1     b;
    STRING1     c;
END;

originalData := DATASET
    (
        [
            {1,'A', 'B', 'C'},
            {2,'B', 'B', 'C'},
            {3,'C', 'B', 'C'},
            {4,'D', 'B', 'C'},
            {5,'E', 'B', 'C'},
            {6,'F', 'B', 'C'},
            {7,'G', 'B', 'C'},
            {8,'H', 'B', 'C'},
            {9,'I', 'B', 'C'}
        ],
        DataRec
    );
```

#Code Snippets

##Horizontal Slicing:
```
OUTPUT(originalData[1..5]) // Outputs the first 5 elements of the dataset originalData
```
Note: The index in ECL starts from 1 rather than 0. CAREFUL folks!

##Vertical Slicing:
```
OUTPUT(originalData, {id, a, b});
```


##Generate 2D Matrix
```
typeA := RECORD
		UNSIGNED rowNumber;
		UNSIGNED columnNumber;
		UNSIGNED valueNumber;
END;

typeA transA(typeA L, UNSIGNED c) := TRANSFORM
		SELF.rowNumber := c;
		SELF := L;
END;

typeA transB(typeA L, UNSIGNED c) := TRANSFORM
		SELF.columnNumber := c;
		SELF.valueNumber := RANDOM();
		SELF := L;
END;

UNSIGNED M := 10;
UNSIGNED N := 10;

row_table := DISTRIBUTE(NORMALIZE(DATASET([{0,0,0}], typeA), M, transA(LEFT, COUNTER)), rowNumber);
OUTPUT(row_table, NAMED('rows'));

gen_table := NORMALIZE(row_table, N, transB(LEFT, COUNTER));

OUTPUT(gen_table, NAMED('gen_table'));

```