# High-availability AWS architecture

The Terraform modules separate network design, application capacity and database resources. Review the module inputs and outputs to trace how resource identifiers pass between layers. The public edition omits the original root configuration and setup guide. Supply fresh database credentials through a secret manager in an isolated environment.
