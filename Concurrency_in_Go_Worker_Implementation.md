Concurrency in Go Worker Implementation

https://github.com/sat-h/go-queue/blob/673e79ecbc6e51178b49b807107e7197bb5fa3e4/internal/worker/worker.go#L19

/internal/worker/worker.go

```go
func (w *Worker) Start(ctx context.Context) {
	jobs := make(chan job.Job)

	go w.poll(ctx, jobs) // Q1

	for {
		select {
		case j := <-jobs:
			go w.handleJob(ctx, j)
		case <-ctx.Done():
			log.Println("Worker shutting down")
			return
		}
	}
}
```

## :question: Q1. Doesn't the jobs channel need to be passed in as as pointer?

### :bulb: A1. 

#### In Go, channels are reference types

The poll function in the Worker struct accepts a channel jobs as a parameter, but it is not passed as a pointer. Instead, it is passed as a channel of type chan<- job.Job, where chan<- indicates that the channel is only used for sending data.

In Go, channels are reference types, so they are inherently passed by reference. This means you do not need to explicitly pass a channel as a pointer (e.g., *chan job.Job) unless you need to reassign the channel itself within the function. In this case, the function only uses the channel for sending jobs, so passing it as chan<- job.Job is appropriate and idiomatic.

<br>
## :question: Q2. What would happen if w.poll is not run as a goroutine?

### :bulb: A2. 

The poll function would block the execution of the subsequent code in the Start method.

If poll is not run as a goroutine, the for loop in it will never break unless the context receives a cancel.

<br>
## :question: Q3. Explain ```if err == redis.Nil```
### :bulb: A3.
The w.Queue.Dequeue(ctx) method attempts to remove and retrieve a job from the Redis queue.
If the queue is empty, Dequeue returns the redis.Nil error, which is a special error indicating that there is no data to retrieve.

<br>
## :question: Q4. Does ```w.Queue.Dequeue(ctx)``` dequeue a single job at a time?

### :bulb: A4. Yes, under the hood of redis.Dequeue, the LPop command is executed, which removes and retrieves the first element from a list stored at a specific key. It operates on a first-in, first-out (FIFO) basis, making it a natural choice for queue-like behavior.
