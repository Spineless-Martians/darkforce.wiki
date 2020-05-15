Here is a high level breakdown of all components:

* Webb based GUI
* Scheduler
* DAG
* Worker

## DAG
* Operator
* Collection of tasks
* Dependencies
* Dag run

## Operator
```rust
RustOperator(
            task_id='python_1',
            rust_callable=|| println!("hello world!")
    )
```