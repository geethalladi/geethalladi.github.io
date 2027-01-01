---
title: "Graph Algorithms in Python"
date: 2027-01-01
layout: post
description: "Modelling day to day problems using Graphs"
categories:
- algorithms
tags:
- graph
- python
- algorithms
- topo
- sort
- graphlib
---

# Table of Contents

1.  [Graph algorithms in Python](#orga2c612d)
    1.  [Intent](#orga741328)
    2.  [Real world Problem](#org3b4e39a)
    3.  [Identify Components](#org85d56d1)
    4.  [Implementation with Graphlib](#org048cc3a)
    5.  [Possible Next Steps](#org253b500)
    6.  [References](#org119e6d3)



<a id="orga2c612d"></a>

# Graph algorithms in Python


<a id="orga741328"></a>

## Intent

The secret to using Graph algorithms is not around the algorithms or their implementation. It is modelling a real-world problem as input that an algorithm can process. Once you can see where an algorithm applies, you start finding it everywhere.

A handful of graph algorithms covers many everyday problems involving relationships and dependencies. This post covers one: **topological sort**, which orders items so that each comes after everything it depends on.


<a id="org3b4e39a"></a>

## Real world Problem

The following are some of the examples of problems which involve dependencies / relations

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="org-left" />

<col  class="org-left" />

<col  class="org-left" />
</colgroup>
<thead>
<tr>
<th scope="col" class="org-left">Problem</th>
<th scope="col" class="org-left">Node</th>
<th scope="col" class="org-left">Depends on</th>
</tr>
</thead>
<tbody>
<tr>
<td class="org-left">Course scheduling</td>
<td class="org-left">Course</td>
<td class="org-left">Prerequisite courses</td>
</tr>

<tr>
<td class="org-left">Package install</td>
<td class="org-left">Library</td>
<td class="org-left">Libraries it needs</td>
</tr>

<tr>
<td class="org-left">Batch pipelines</td>
<td class="org-left">Job</td>
<td class="org-left">Upstream jobs</td>
</tr>
</tbody>
</table>


<a id="org85d56d1"></a>

## Identify Components

Identify the components involved by asking the following questions

1.  What do I want ? One valid order, or groups that can run together
2.  What are the nodes? (a course, a library, a batch job)
3.  What forms the edge between them? "A must finish before B"


<a id="org048cc3a"></a>

## Implementation with Graphlib


### Defining the course dependencies

```python
    # Courses and its needed pre-requisites
    courses = {
        'CS329Z': {'CS336', 'CS329A'},
        'CS329A': {'CS336'},
        'CS336': {'CS101'},
        'CS229': {'CS101'}
    }
```



### Output the order of taking the courses

```python
    from graphlib import TopologicalSorter

    ts = TopologicalSorter(courses)
    # simple static order of courses
    assert list(ts.static_order()) == ['CS101', 'CS336', 'CS229', 'CS329A', 'CS329Z']
```

### With Process hook

Define a hook function to process / work on a single course

```python
    def complete(course, queue):
        """Complete the course"""
        print(f"Working on the course {course}")
        queue.append(course)
        print(f"Completing the course {course}")
```

### Writing the entire template

```python
    from collections import deque

    def complete_all_courses(ts: TopologicalSorter):
        """
        Complete all the coruses defined in the Topological Sorter
        """
        completed = deque()
        ts.prepare()
        while ts.is_active():
            for course in ts.get_ready():
                complete(course, completed)
            ts.done(completed.popleft())

    ts = TopologicalSorter(courses)
    complete_all_courses(ts)
```

<a id="org253b500"></a>

## Possible Next Steps

-   Peel back the onion - understand the internals of the algorithm and its complexity
-   Which data structures make computing the order efficient?
-   Processing the tasks / nodes in parallel


<a id="org119e6d3"></a>

## References

-   [Graphlib - Python Docs](https://docs.python.org/3/library/graphlib.html)
