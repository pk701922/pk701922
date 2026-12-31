#include <stdio.h>
#define INF 9999
#define V 5

void dijkstra(int graph[V][V], int src)
{
    int dist[V], visited[V] = {0};
    int i, j, min, u;

    for(i = 0; i < V; i++)
        dist[i] = INF;

    dist[src] = 0;

    for(i = 0; i < V-1; i++)
    {
        min = INF;
        u = -1;

        for(j = 0; j < V; j++)
        {
            if(!visited[j] && dist[j] < min)
            {
                min = dist[j];
                u = j;
            }
        }

        if(u == -1)
            break;

        visited[u] = 1;

        for(j = 0; j < V; j++)
        {
            if(!visited[j] && graph[u][j] &&
               dist[u] + graph[u][j] < dist[j])
            {
                dist[j] = dist[u] + graph[u][j];
            }
        }
    }

    printf("Shortest distances from source:\n");

    for(i = 0; i < V; i++)
        printf("%d to %d = %d\n", src, i, dist[i]);
}

int main()
{
    int graph[V][V] = {
        {0, 4, 2, 0, 0},
        {4, 0, 1, 5, 0},
        {2, 1, 0, 8, 10},
        {0, 5, 8, 0, 2},
        {0, 0, 10, 2, 0}
    };

    dijkstra(graph, 0);

    return 0;
}
