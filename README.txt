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

	Tests were executed with REPS = 1000000 for each SIZE.
	Running times were recorded from the Gradle test report
	(build/reports/tests/test/index.html) in milliseconds.

	SIZE 10
	                          #1
	testArrayListAddRemove:   52
	testLinkedListAddRemove:  21
	testArrayListAccess:      6
	testLinkedListAccess:     10

	SIZE 100
	                          #1
	testArrayListAddRemove:   68
	testLinkedListAddRemove:  34
	testArrayListAccess:      12
	testLinkedListAccess:     20

	SIZE 1000
	                          #1
	testArrayListAddRemove:   141
	testLinkedListAddRemove:  30
	testArrayListAccess:      13
	testLinkedListAccess:     249

	SIZE 10000
	                          #1
	testArrayListAddRemove:   1026
	testLinkedListAddRemove:  20
	testArrayListAccess:      12
	testLinkedListAccess:     2924

	listAccess - which type of List is better to use, and why?

		ArrayList is better for access. ArrayList.get(index) is O(1)
		because it uses an underlying array with direct index lookup.
		LinkedList.get(index) is O(n) because it must traverse the
		linked nodes from the beginning to reach the desired index.
		Our data confirms this: ArrayList access stays flat at ~6-13ms
		across all sizes, while LinkedList access grows from 10ms to
		2924ms as size increases from 10 to 10000.

	listAddRemove - which type of List is better to use, and why?

		LinkedList is better for add/remove at the beginning of the list.
		LinkedList.add(0, element) and LinkedList.remove(0) are O(1)
		because they only update the head pointer. ArrayList.add(0, element)
		and ArrayList.remove(0) are O(n) because all existing elements must
		be shifted. Our data confirms this: LinkedList stays flat at ~20-34ms
		while ArrayList grows from 52ms to 1026ms as size increases.
