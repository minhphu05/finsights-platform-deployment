# Kafka Helm chart

This chart deploys the official Apache Kafka JVM image in single-node KRaft combined mode. It is sized for the current two-node K3s footprint and is private to the cluster.

## Current sizing

- One broker/controller pinned to `finsights-prod-node-01`.
- CPU request/limit: `500m` / `1`; memory request/limit: `768Mi` / `1Gi`.
- JVM heap: `256Mi` initial, `512Mi` maximum.
- One `20Gi` `local-path` PVC for Kafka logs and metadata.
- ClusterIP endpoint: `kafka.finsights-platform.svc.cluster.local:9092`.
- NetworkPolicy allows clients from the `finsights-platform` and `orchestration` namespaces.

The broker uses replication factor 1 because this topology has only one broker. It has no broker or disk redundancy; loss of node 1 or its local disk will stop Kafka and may lose unreplicated messages. Keep the cluster ID stable when retaining the PVC. Back up or export topics before replacing the PVC.

The Apache image receives its KRaft and listener settings through the documented `KAFKA_*` environment variables. Kafka clients must use the in-cluster endpoint; no NodePort or public ingress is created. This initial chart uses plaintext inside the cluster, with namespace-level ingress restrictions. Add SASL/TLS before allowing untrusted workloads onto either namespace.

## RabbitMQ transition

Platform values set RabbitMQ to zero replicas while Kafka is introduced. Existing services that still use `RABBITMQ_URL` will not publish or consume until they are migrated and their Kafka client settings are deployed. Do not delete the RabbitMQ PVC until its old messages and data are no longer needed.

The chart is managed by Argo CD through `applications/kafka.yaml`; the platform root Application automatically discovers that manifest.
