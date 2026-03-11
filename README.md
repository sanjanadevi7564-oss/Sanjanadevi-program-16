# BFS Traversal Program
graph = {
    0: [1, 2],
    1: [3, 4],
    2: [],
    3: [],
    4: []
}

visited = []
queue = []

def bfs(node):
    visited.append(node)
    queue.append(node)

    while queue:
        s = queue.pop(0)
        print(s, end=" ")

        for i in graph[s]:
            if i not in visited:
                visited.append(i)
                queue.append(i)

bfs(0)# Sanjanadevi-program-16
