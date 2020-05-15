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
An operator describes a single task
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

## Scheduler
Schedules a DAG run or tasks instances. A task will only be run once in a DAG run unless cleared.
If a task is cleared, the scheduler will reschedule the task and it will be run again.
When clearing a task, all the downstream tasks should be cleared as well by default.

## DAG monitor
Watches DAG files and dynamically loads and schedules them.