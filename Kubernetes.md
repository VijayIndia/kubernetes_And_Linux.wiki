---
Replication controller and Replicasets
---


**Replication controller**

1. provides an additional functionality to the pods which is providing replicas.
2. The replication controller monitors pods and automatically restarts them if they fail. Also, if the whole node fails, the replication controller respawn all the pods of that node on some different node whereas in case of pods, once they dies, they won&#39;t be spawn again unless and until they are wrapped around replication controller or replica set.
3. The scope of replication controller is decided by the label-selectors. Whichever pod matches its label with the provided selector, that will be managed by the replication controller.
4. A replication controller continuously monitors the list of running pods by running a reconciliation loop and ensures that the specified number of replicas are always running. It maintains the replicas in two ways:

1. By creating new replicas if the actual replicas are less than the desired replicas
2. By removing extra replicas if the actual replicas are more than the desired replicas
3. A pod created manually
4. A label of an existing pod&#39;s changes to a value which is same as the replication controller label-selector
5. Someone decreases the desired number of pods

![Replication controller](https://user-images.githubusercontent.com/15185122/137596308-0f1e31df-8a24-4f62-b965-957a5b6a7372.png)

**Structure of Replication Controller YML**

The manifest file of replication file consist of the following fields:

- **apiVersion** : This field specifies the version of kubernetes Api to which the object belongs. ReplicationController belongs to v1 apiVersion.
- **kind** : This field specify the type of object for which the manifest belongs to. Here, it is ReplicationController.
- **metadata** : This field includes the metadata for the object. It mainly includes two fields: name and labels of replication controller.
- **spec** : This field specifies the label selector to be used to select the pods, number of replicas of the pod to be run and the container or list of containers which the pod will run. In the above example, we are running 3 replicas of nginx container.


![Structure](https://user-images.githubusercontent.com/15185122/137596410-cb7cca5b-cf30-4992-85b1-039a60e09837.png)

| **Commands** | **Specification** |
| --- | --- |
| _kubectl create -f rc-definition.yml_ | Create a ReplicationController |
| _Kubectl get replicationcontroller_ | Get the ReplicationController |
| _Kubectl scale --replicas=6 replicacontroller (TYPE)myapp-replicacontroller(NAME)_<br/> _Kubectl scale –replicas=6 -f rc-definition.yml_| Scale the replicas |
| _Kubectl replace -f rc-definition.yml_ | Update the value replicas in yml file |
| 1. _kubectl delete rc myapp-replicacontroller_ <br/>2. _kubectl delete -f rc-definition.yml_ | Delete replication controller |

**Replica Set**

The replica set are also known as next generation replication controller.

|**Replica controller**|**Replica Set**|
| :- | :- |
|<p>Equality based selector</p><p>1) Equality based selectors allow filtering by label keys and values. Matching objects must satisfy all of the specified label constraints, though they may have additional labels as well. </p><p>2) ` `= , == , !=</p><p>For example, if we provide the following selectors:<br>**env = prod<br>tier != frontend**<br>Here, we’ll select all resources with key equal to environment and value equal to production. The latter selects all resources with key equal to tier and value distinct from frontend, and all resources with no labels with the tier key.</p><p></p>|<p>Set based selector</p><p>1) Set-based label selectors allow filtering keys according to a set of values.</p><p>2) in , notin, exists</p><p>For example, if we provide the following selectors:<br>**env in (prod, qa)<br>tier notin (frontend, backend)<br>partition**<br>Here, in the first selector will selects all resources with key equal to environment and value equal to production or qa.<br>The second example selects all resources with key equal to tier and values other than frontend and backend, and all resources with no labels with the tier key. The third example selects all resources including a label with key partition; no values are checked.</p> <p>selector: matchLabels: env: prod matchExpressions: - { key: tier, operator: In, values: [frontend] }</p>|

![structure-replicaset](https://user-images.githubusercontent.com/15185122/137596489-6e6f4d94-c072-4398-a46f-8b64f84bbe51.png)

| **Commands** | **Specification** |
| --- | --- |
| _kubectl create -f rs-definition.yml_ | Create a Replicationset |
| _Kubectl get replicaset_ | Get the Replicationset |
| _Kubectl scale --replicas=6 replicaset (TYPE)myapp-replicaset(NAME)_<br/>_Kubectl scale –replicas=6 -f rs-definition.yml_| Scale the replicas |
| _Kubectl replace -f rs-definition.yml_ | Update the value replicas in yml file |
| 1. _kubectl delete rs myapp-replicacontroller_ <br/>2. _kubectl delete -f rs-definition.yml_ | Delete replication set |

![Kubernetes_Architecture](https://user-images.githubusercontent.com/15185122/211121491-521d74eb-ba10-42b8-a045-9aee49824135.png)

