# Assignment: Snapshot List Iterator

## Description

Implement a snapshot iterator for a list.

When the iterator is constructed, you should make a copy of the input list. Then the iterator goes over the list from front to back.

You can use the methods of the `List` interface and modify the copy of the list in the iterator. You should not modify the list input itself.

## Requirements

The implementation should follow these specifications:

```java
class SnapshotListIterator<V> implements Iterator<V> {

    /**
     * Creates a copy of the argument to iterate over.
     *
     * @param input the list to iterate over
     */
    public SnapshotListIterator(List<V> input) {
        // Implementation should create a copy of the input list
    }

    /**
     * Returns whether the iterator has another value it can return.
     *
     * @return true if there is another element to return, false otherwise
     */
    @Override
    public boolean hasNext() {
        // TODO
    }

    /**
     * Returns the next element in the list.
     *
     * @return the next element
     * @throws NoSuchElementException if there is no next element
     */
    @Override
    public V next() throws NoSuchElementException {
        // TODO
    }

    /**
     * Skips over the element that would have been returned next.
     * @throws NoSuchElementException if there are no elements to iterate over left
     */
    @Override
    public void remove() throws NoSuchElementException {
        // TODO
    }
}
```

## Project Structure

- `app/src/main/java/org/example/App.java`: Main entry point.
- `app/src/main/java/org/example/utils/ArrayUtils.java`: Utilities for generating, checking, and manipulating arrays.
- `app/src/main/java/org/example/utils/PerformanceUtils.java`: Utilities for measuring execution time and memory usage.

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 11 or higher.
- Gradle (included via Gradle Wrapper).

### Running the Application

To run the main application:

```bash
./gradlew run
```

### Running Tests

To execute the unit tests:

```bash
./gradlew test
```
