COMP 313/413 Project 2 Report

TestList.java and TestIterator.java

	TODO also try with a LinkedList - does it make any difference?

		No behavioral difference. All tests pass identically with either
		ArrayList or LinkedList. Both implement the same List interface,
		so all methods (add, remove, contains, iterator, etc.) work the
		same way. The only difference is performance, not behavior.

TestList.java

	testRemoveObject()

		list.remove(5); // what does this method do?

			This calls remove(int index). It removes the element at
			index 5 (position-based removal). In our case, it removes
			the value 77 that was at index 5. It does NOT remove the
			value 5 from the list.

		list.remove(Integer.valueOf(5)); // what does this one do?

			This calls remove(Object o). It removes the first occurrence
			of the value 5 from the list (object-based removal). It
			searches the list for an element equal to 5 and removes it.

TestIterator.java

	testRemove()

		i.remove(); // what happens if you use list.remove(77)?

			Using list.remove(Integer.valueOf(77)) while iterating would
			throw a ConcurrentModificationException. You cannot modify a
			list directly while an iterator is active. The iterator's
			remove() method is the safe way to remove elements during
			iteration because it updates the iterator's internal state.

TestPerformance.java

	Tests were executed 3 times for each SIZE (10, 100, 1000, and 10000)
	with REPS = 1000000. Running times were recorded in milliseconds from
	the Gradle test report (build/reports/tests/test/index.html).

	SIZE 10
	                          #1   #2   #3
	testArrayListAddRemove:   49   49   54
	testLinkedListAddRemove:  22   19   22
	testArrayListAccess:      7    8    7
	testLinkedListAccess:     9    9    10

	SIZE 100
	                          #1   #2   #3
	testArrayListAddRemove:   75   66   66
	testLinkedListAddRemove:  20   21   27
	testArrayListAccess:      8    9    14
	testLinkedListAccess:     21   17   20

	SIZE 1000
	                          #1   #2   #3
	testArrayListAddRemove:   147  224  205
	testLinkedListAddRemove:  26   27   33
	testArrayListAccess:      15   12   13
	testLinkedListAccess:     263  399  404

	SIZE 10000
	                          #1   #2   #3
	testArrayListAddRemove:   1971 1598 1973
	testLinkedListAddRemove:  34   32   46
	testArrayListAccess:      17   19   22
	testLinkedListAccess:     4837 4676 5140

	listAccess - which type of List is better to use, and why?

		ArrayList is better for access. ArrayList.get(index) is O(1)
		because it uses an underlying array with direct index lookup.
		LinkedList.get(index) is O(n) because it must traverse the
		linked nodes from the beginning to reach the desired index.
		Our data confirms this: ArrayList access stays flat at ~7-22ms
		across all sizes, while LinkedList access grows from 9ms to
		4837ms as size increases from 10 to 10000.

	listAddRemove - which type of List is better to use, and why?

		LinkedList is better for add/remove at the beginning of the list.
		LinkedList.add(0, element) and LinkedList.remove(0) are O(1)
		because they only update the head pointer. ArrayList.add(0, element)
		and ArrayList.remove(0) are O(n) because all existing elements must
		be shifted. Our data confirms this: LinkedList stays flat at ~19-46ms
		while ArrayList grows from 49ms to 1973ms as size increases.
