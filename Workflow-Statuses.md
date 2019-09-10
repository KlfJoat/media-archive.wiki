The media-archive system takes the media through a workflow.  The steps of this workflow are known as statuses.  

Aside from the first transitional state, different types of media will skip or run certain statuses, and may run different tools to perform the same action.

The full workflow is...

| insert disc    | `udev` dispatch     | [ripping](https://github.com/KlfJoat/media-archive/wiki/Status:-Ripping) | done            | ripped           | conditions met      | LQtranscoding    | done            | pause            | enter metadata | metadata      | click done     | entered          | conditions met      | HQtranscoding    | done            | transcoded |
| ------------- | ------------------- | ---------------- | --------------- | ---------------- | ------------------- | ---------------- | --------------- | ---------------- | -------------- | ------------- | -------------- | ---------------- | ------------------- | ---------------- | --------------- | ---------- |
| manual action | conditional trigger | automatic action | natural trigger | in-between state | conditional trigger | automatic action | natural trigger | in-between state | manual trigger | manual action | manual trigger | in-between state | conditional trigger | automatic action | natural trigger | end state  |

***


The different conditional workflows are documented below.

(TODO)