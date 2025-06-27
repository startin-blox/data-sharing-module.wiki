# Architecture diagram

![FDC.drawio_1_](uploads/0175beda6ab967ae99ffc16ba5b32e09/FDC.drawio_1_.png)

Here is a focused version of [the complete diagram available here](https://drive.google.com/file/d/1GDHzEVMzQtzNUQdktALaFFl8psVHsu6A/view)

# Overall concept

The overall principles are that:
- we have a unified OIDC Provider for portals to authenticate against before calling dataservers endpoints
- Dataservers allows enterprises to assign access control rights to portals
- Dataservers are using token introspection on the OIDC Provider to validate portals, before filtering their data endpoints based on the scopes associated with the provided tokens
- The list of possible scopes is shared among everybody
- OFN and Locavora will act as our test platforms
- The data permissionning module is directly integrated into those platforms admin page