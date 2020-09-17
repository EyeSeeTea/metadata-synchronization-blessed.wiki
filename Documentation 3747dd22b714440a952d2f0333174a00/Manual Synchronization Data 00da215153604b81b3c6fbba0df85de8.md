# Manual Synchronization / Data

Events synchronization will send  data elements from your source instance to your destination instance. 

Within this section we explain the manual synchronization interface but, if you create a data syncrhonization [directly as a rule](link to rule), the process **is the same** with a couple additional of steps. 

if the metadata in the source and destination instance is different then you need to map their metadata before attempting any data synchronization operation Read more about mapping process here

![Manual%20Synchronization%20Data%2000da215153604b81b3c6fbba0df85de8/eng.png](Manual%20Synchronization%20Data%2000da215153604b81b3c6fbba0df85de8/eng.png)

A couple of common use cases: 

- one country sending to a region the data they have gathered for a specific program.
- Synching data between dev and production instances

*MD Sync* let you to sync :

- **Aggregated Data** (Dataset)
- **Events** (Program) with:
    - **Indicators**: The formula for that indicator will be calculated locally and on the destination they will receive the result
    - **Data** **elements**

The process is similar in both cases. Read about it here

[Manual Sync / Data / Events Synchronization](Manual%20Sync%20Data%20Events%20Synchronization%2079c989f64cbb45eba73ef227eb494176.md)

[Manual Sync / Data / Aggregated data](Manual%20Sync%20Data%20Aggregated%20data%2093b3d3a9ef4e402bbf3da20927e4a604.md)