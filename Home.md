What is GitOps ? uses Git to manage Kubernetes Cluster 

It's a new concept introduced by Weave and seems to be the new trend for managing Kubernetes applications.
GitOps is a way to do Kubernetes cluster management and application delivery. It works by using Git as a single source of truth for declarative infrastructure and applications.

It is very similar to infrastructure as code, the main goal is to avoid developers or Ops to manage Kubernetes resources from their own kubectl. It could be resumed by Operations by Pull Request. No new stuff for now. 
[gitOps](https://dev.to/stack-labs/manage-your-secrets-in-git-with-sops-for-kubectl-kustomize-45b5)


Argo CD



    Argo CD is a declarative, GitOps continuous delivery tool for Kubernetes.

Argo CD tracks all the changes made in a repository to deploy the desired application state.
ArgoCD ist ein open source GitOps Werkzeug für das Deployment von Anwendungen in K8s Cluster.
Anwendungen werden in Form von Code in Git-Repositories abgelegt, wobei eine ganze Reihe von Formaten unterstützt wird (Kustomize, Helm, plain yaml, ...). Diese Anwendungen können dann in die gewünschten Cluster bzw. Namespaces eingespielt werden, wobei neue Versionen im Git zu einem Update führen. Dabei ist es möglich, manuell oder automatisch synchronisieren zu lassen.
Es werden eine Weboberfläche und ein CLI-Tool für die Interaktion angeboten. Es gibt hierbei eine Rollen- und Gruppen-basierte Zugriffssteuerung.
ArgoCD ist neben Argo-Workflows und weiteren Anwendungen ein Teil des Argo- Projektes von Intuit.
Ein Betreiben von ArgoCD direkt im Cluster ist einfach möglich mit den direkt zur Verfügung gestellten YAML-Manifesten.


[ArgoCD](https://dev.to/stack-labs/gitops-demo-with-argo-cd-and-ksops-on-gke-2a0l)