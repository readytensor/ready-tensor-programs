<!-- Generated from Ready Tensor assessment knowledge-graph-preassessment. Edit the converter, not this file. -->

# Knowledge Graph Developer Pre-Assessment

[⬅️ All quizzes](./README.md)

Evaluate your readiness for the Knowledge Graph Developer Certification program.

- This assessment contains both REQUIRED and PREFERRED knowledge questions
- Answer based on your actual knowledge - guess if unsure, but be honest
- Questions test real understanding, not just familiarity
- Takes 15-20 minutes - your results will show specific preparation recommendations

**How to use it:** answer each question yourself, then open **Show answer** to check. There are 17 questions.

---

### 1. What will this Python code output?

_Python & Data Fundamentals_

```python
data = {'nodes': [{'id': 'A'}, {'id': 'B'}], 'edges': [{'from': 'A', 'to': 'B'}]}
print(len(data['nodes']) + len(data['edges']))
```

- **A.** 3
- **B.** 2
- **C.** 1
- **D.** 4

<details>
<summary>Show answer</summary>

**Answer: A.** 3

The dictionary contains 2 node items and 1 edge item. len(data['nodes']) is 2 and len(data['edges']) is 1, so the sum is 3.

</details>

### 2. Which data structure is best for representing a graph in Python?

_Python & Data Fundamentals_

- **A.** List of lists
- **B.** Dictionary with adjacency lists or sets
- **C.** Single flat list
- **D.** String concatenation

<details>
<summary>Show answer</summary>

**Answer: B.** Dictionary with adjacency lists or sets

Partly right: A (20 of 100 points).

An adjacency list representation using a dict of lists/sets maps each node to its neighbors. It's memory-efficient for sparse graphs and supports fast neighbor lookups.

</details>

### 3. What is the purpose of JSON in knowledge graph applications?

_Python & Data Fundamentals_

- **A.** To format text for display only
- **B.** To store and exchange structured data including entities and relationships
- **C.** To compress large files
- **D.** To encrypt sensitive data

<details>
<summary>Show answer</summary>

**Answer: B.** To store and exchange structured data including entities and relationships

JSON provides a lightweight, structured way to exchange entities, properties, and relationships between services. Many KG pipelines ingest/export JSON for interoperability.

</details>

### 4. In graph terminology, what is a 'node' (or 'vertex')?

_Graph Theory Basics_

- **A.** A connection between two entities
- **B.** An individual entity or data point in the graph
- **C.** A database table
- **D.** A query operation

<details>
<summary>Show answer</summary>

**Answer: B.** An individual entity or data point in the graph

A node (vertex) represents an entity in the graph—such as a person, product, or concept—about which we may store properties and connect via edges.

</details>

### 5. What is an 'edge' in a graph?

_Graph Theory Basics_

- **A.** The boundary of the graph visualization
- **B.** A relationship or connection between two nodes
- **C.** An error in the graph data
- **D.** A data validation rule

<details>
<summary>Show answer</summary>

**Answer: B.** A relationship or connection between two nodes

An edge models a relationship between two nodes (e.g., WORKS_FOR, PURCHASED). Edges may be directed or undirected and can carry properties.

</details>

### 6. What is Named Entity Recognition (NER) in NLP?

_NLP & Text Processing_

- **A.** Translating text to different languages
- **B.** Identifying and classifying entities (people, places, organizations) in text
- **C.** Checking text for spelling errors
- **D.** Converting text to speech

<details>
<summary>Show answer</summary>

**Answer: B.** Identifying and classifying entities (people, places, organizations) in text

NER identifies spans of text that correspond to real-world entities (like PERSON, ORG, LOC) and classifies them into predefined categories. It's a key step before building KGs.

</details>

### 7. In the context of knowledge graphs, what are 'entities'?

_NLP & Text Processing_

- **A.** Database connections
- **B.** Real-world objects, people, places, or concepts mentioned in text
- **C.** Programming functions
- **D.** File formats

<details>
<summary>Show answer</summary>

**Answer: B.** Real-world objects, people, places, or concepts mentioned in text

Entities are the real-world objects (people, places, organizations, concepts) that become nodes in the graph, typically extracted from text during IE pipelines.

</details>

### 8. What is Cypher in Neo4j?

_Graph Databases & Neo4j · preferred_

- **A.** An encryption method
- **B.** A query language for graph databases
- **C.** A data compression algorithm
- **D.** A visualization tool

<details>
<summary>Show answer</summary>

**Answer: B.** A query language for graph databases

Partly right: D (20 of 100 points).

Cypher is a declarative query language for property graphs in Neo4j. It allows pattern matching over nodes and relationships to query and manipulate graph data.

</details>

### 9. What does this Cypher query do?

_Graph Databases & Neo4j · preferred_

```cypher
MATCH (p:Person)-[:WORKS_FOR]->(c:Company)
RETURN p.name, c.name
```

- **A.** Creates new person and company nodes
- **B.** Finds all people who work for companies and returns their names
- **C.** Deletes person-company relationships
- **D.** Updates company information

<details>
<summary>Show answer</summary>

**Answer: B.** Finds all people who work for companies and returns their names

MATCH finds Person nodes with outgoing WORKS_FOR relationships to Company nodes; RETURN outputs the matched person and company names.

</details>

### 10. What is relationship extraction in NLP?

_Entity Extraction & Relationships · preferred_

- **A.** Removing relationships from text
- **B.** Identifying and classifying relationships between entities in text
- **C.** Creating random connections between words
- **D.** Sorting text alphabetically

<details>
<summary>Show answer</summary>

**Answer: B.** Identifying and classifying relationships between entities in text

Relationship extraction detects and classifies the semantic relations (e.g., WORKS_FOR, LOCATED_IN) between entities identified in text.

</details>

### 11. What is entity linking (or entity resolution)?

_Entity Extraction & Relationships · preferred_

- **A.** Creating hyperlinks in documents
- **B.** Connecting extracted entities to known entities in a knowledge base
- **C.** Linking different documents together
- **D.** Creating network connections

<details>
<summary>Show answer</summary>

**Answer: B.** Connecting extracted entities to known entities in a knowledge base

Entity linking disambiguates mentions in text by mapping them to canonical entities in a knowledge base (e.g., linking 'Apple' to the company, not the fruit).

</details>

### 12. What is the main challenge in building knowledge graphs from unstructured text?

_Knowledge Graph Construction · preferred_

- **A.** Text is too long to process
- **B.** Extracting structured relationships and entities from free-form text accurately
- **C.** Text files are too large
- **D.** Text contains only numbers

<details>
<summary>Show answer</summary>

**Answer: B.** Extracting structured relationships and entities from free-form text accurately

The central challenge is accurately extracting structured entities and relations from noisy, ambiguous natural language at scale with acceptable precision and recall.

</details>

### 13. What is an ontology in the context of knowledge graphs?

_Knowledge Graph Construction · preferred_

- **A.** A type of database
- **B.** A formal specification of concepts, relationships, and rules in a domain
- **C.** A visualization technique
- **D.** A machine learning algorithm

<details>
<summary>Show answer</summary>

**Answer: B.** A formal specification of concepts, relationships, and rules in a domain

Partly right: D (20 of 100 points).

An ontology defines the domain schema—concepts (classes), their properties, relationships, and constraints—that guide consistent KG construction and querying.

</details>

### 14. What is a 'path' in graph analysis?

_Graph Analytics & Querying · preferred_

- **A.** A file system directory
- **B.** A sequence of nodes connected by edges
- **C.** A database index
- **D.** A query optimization technique

<details>
<summary>Show answer</summary>

**Answer: B.** A sequence of nodes connected by edges

A path is an ordered sequence of nodes connected by edges where each consecutive pair is adjacent. Paths enable reachability and route-based queries.

</details>

### 15. What is the purpose of graph traversal algorithms?

_Graph Analytics & Querying · preferred_

- **A.** To delete nodes from the graph
- **B.** To systematically explore nodes and edges to find patterns or paths
- **C.** To compress the graph data
- **D.** To encrypt the graph structure

<details>
<summary>Show answer</summary>

**Answer: B.** To systematically explore nodes and edges to find patterns or paths

Traversals (e.g., BFS/DFS) explore the graph to discover nodes/edges, compute connectivity and paths, and serve as the basis for many analytics.

</details>

### 16. Which is NOT a typical use case for knowledge graphs?

_Applications & Use Cases · preferred_

- **A.** Recommendation systems
- **B.** Question answering systems
- **C.** Image pixel manipulation
- **D.** Semantic search

<details>
<summary>Show answer</summary>

**Answer: C.** Image pixel manipulation

Knowledge graphs power recommendations, QA, and semantic search. Image pixel manipulation is a computer vision task, not a graph reasoning use case.

</details>

### 17. How do knowledge graphs enhance search and discovery?

_Applications & Use Cases · preferred_

- **A.** By making searches faster only
- **B.** By enabling semantic understanding and contextual relationships between concepts
- **C.** By storing more text data
- **D.** By using more servers

<details>
<summary>Show answer</summary>

**Answer: B.** By enabling semantic understanding and contextual relationships between concepts

By modeling entities and their relationships, KGs support semantic search—retrieving results based on meaning and context rather than exact keyword matches.

</details>

---

## How did you do?

The suggested passing score is 70%.

**Outstanding! You're Ready to Excel**  
Excellent knowledge across both required and preferred areas. You're exceptionally well-prepared and will thrive in this program.

**Great Foundation - Ready to Begin**  
You have solid required knowledge and good understanding of preferred topics. You're well-prepared to start this course successfully.

- Focus on the preferred skill areas during the course for maximum benefit
- Use the program to deepen your understanding of advanced concepts

**Some Preparation Will Help**  
You have good potential! A bit of preparation in key areas will set you up for success in this course.

- Review Python programming fundamentals (functions, classes, error handling)
- Learn about graph databases and Neo4j basics
- Practice with NLP libraries like spaCy or NLTK
- Explore entity recognition and relationship extraction concepts
- You can start the course and learn these concepts alongside it

**Let's Build Your Foundation**  
This course will be challenging but rewarding! We recommend some preparation to help you get the most out of the experience.

- Start with Python programming basics and data structures
- Learn about graphs, nodes, and edges conceptually
- Explore basic NLP and text processing techniques
- Practice with JSON data and APIs
- Consider prerequisite courses in data science
- Remember: everyone starts somewhere, and we're here to help!
