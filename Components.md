Here is a high level breakdown of all components:

* Webb based GUI
* Scheduler
* DAG
* Worker
* File monitor

## DAG
* Operator
* Collection of tasks
* Dependencies
* Dag run

## Operator
```rust
RustOperator(
     task_id='rust_1',
     rust_callable=|| println!("hello world!")
 )
```

## Dependencies
```rust
op1.set_downstream(op2)
op2.set_downstream(op3)
op3.set_upstream(op4)
```