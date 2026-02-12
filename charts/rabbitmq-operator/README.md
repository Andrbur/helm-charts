## :pushpin: Official Documentation
Official source of RabbitMQ Cluster Operator:

https://www.rabbitmq.com/kubernetes/operator/install-operator


Below is an example template for deploying a RabbitMQ cluster using the RabbitmqCluster Custom Resource.

In this example:

- `definitions.json` content is stored in **AWS Secrets Manager**
- The secret is mounted using **Secrets Store CSI Driver**
- RabbitMQ loads definitions from the mounted file

```yaml
apiVersion: rabbitmq.com/v1beta1
kind: RabbitmqCluster
metadata:
  name: {{ .Chart.Name }}
spec:
  replicas: {{ .Values.replicas }}
  override:
    statefulSet:
      spec:
        template:
          metadata:
            labels:
              app: {{ .Chart.Name }}
              service: {{ .Chart.Name }}
              tag: {{ .Chart.Name }}
          spec:
            affinity:
                podAntiAffinity:
                  preferredDuringSchedulingIgnoredDuringExecution:
                  - podAffinityTerm:
                      labelSelector:
                        matchLabels:
                          app: {{ .Chart.Name }}
                      topologyKey: kubernetes.io/hostname
                    weight: 100
            nodeSelector:
            {{- range $key, $value := .Values.nodeSelector }}
              {{ $key }}: {{ $value }}
            {{- end }}
            serviceAccountName: external-secrets-{{ .Chart.Name }}          
            containers:
            - name: {{ .Chart.Name }}
              volumeMounts:
              - name: secrets-store-inline
                mountPath: "/mnt/definitions.json"
                readOnly: true
            volumes:  
            - name: secrets-store-inline
              csi:
                driver: secrets-store.csi.k8s.io
                readOnly: true
                volumeAttributes:
                  secretProviderClass: {{ .Values.secret_manager.name }}
  resources: {{- toYaml .Values.resources.rabbitmq | nindent 10 }}
  rabbitmq:
    # envConfig: |
    #   RABBITMQ_LOGS="" 
    additionalConfig: |
      log.console = true
      load_definitions = /mnt/definitions.json/users
```
## :lock: Secrets Management

- RabbitMQ definitions are stored in AWS Secrets Manager
- Secrets are mounted into the pod using:
    - secrets-store.csi.k8s.io
    - SecretProviderClass

The file is mounted at:

`/mnt/definitions.json`


RabbitMQ loads definitions via:

load_definitions = /mnt/definitions.json/users

## :gear:  Custom Configuration Examples

Useful examples for advanced RabbitMQ cluster configuration:

&#128073; https://github.com/rabbitmq/cluster-operator/tree/main/docs/examples
