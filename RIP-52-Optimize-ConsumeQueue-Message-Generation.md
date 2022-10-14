## Status

- Current State: Proposed
- Authors: [nowinkeyy](https://github.com/nowinkeyy)
- Shepherds: [lizhanhui](https://github.com/lizhanhui)
- Mailing List discussion: dev@rocketmq.apache.org
- Pull Request:
- Released:

## Background & Motivation

### What do we need to do

- Will we add a new module? No.
- Will we add new APIs? Yes.
- Will we add a new feature? Yes.

### Why should we do that

- Are there any problems of our current project?

The messages produced by the producer are written to CommitLog, and the ReputMessageService thread generates the ConsumeQueue messages with the CommitLog messages.

The generation of ConsumeQueue messages depends on the ReputMessageService thread. When the message production traffic is heavy, the ConsumeQueue message is generated slowly, resulting in a delay in message consumption.

- What can we benefit from proposed changes?

On top of the ReputMessageService thread, add a thread pool to process messages concurrently.

The ReputMessageService thread takes CommitLog messages in turn and wraps them into tasks, while also logging the message sites to MSG table. After that, the threads in the thread pool will execute tasks, and the threads will query MSG table before writing to the ConsumeQueue to ensure the orderly message submission.

As a result, we can generate ConsumeQueue messages quickly and ensure that the messages are orderly.

## Goals

- What problem is this proposal designed to solve?

To solve the problem of slow ConsumeQueue message generation in a single thread. Refer to above for details.

## Non-Goals

- What problem is this proposal NOT designed to solve?

- Are there any limits of this proposal?


## Changes

### Architecture

- The old way

1.The producer sends message to the broekr

2.The broker writes the message to CommitLog

3.The ReputMessageService thread sequentially scans CommitLog messages and wraps them as DispatchRequest

4.The ReputMessageService thread executes DispatchRequest sequentially, generates ConsumeQueue messages and write them to ConsumeQueue

![old](https://raw.githubusercontent.com/wiki/apache/rocketmq/assets/RIP-52_reput_old.png)

- The new way

1.The producer sends message to the broekr

2.The broker writes the message to CommitLog

3.The ReputMessageService thread sequentially scans CommitLog messages and wraps them as DispatchRequest(message)

4.The ReputMessageService thread assigns a unique ordered number to each DispatchRequest(message) and wraps DispatchRequest as task into the thread pool

5.Threads in the thread pool execute tasks to generate ConsumeQueue messages and write them to the ConsumeQueue. 
Before committing to the ConsumeQueue, the thread needs to query bitmap to ensure that the message is committed in order 
(meaning that if there are messages before this message that are not written to ConsumeQueue, they will not be committed and invisible, 
if all messages before this message have been written, the message is committed and visible)

![new](https://raw.githubusercontent.com/wiki/apache/rocketmq/assets/RIP-52_reput_new.png)

### Interface Design/Change


### Compatibility, Deprecation, and Migration Plan


### Implementation Outline



### Phase 1


### Phase 2