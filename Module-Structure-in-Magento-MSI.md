# Theory of Operation

![MSI modules ](https://i.imgur.com/asrZMMp.jpg)

Magento 2 is a highly modular system which provides possibilities for extension and customization on many levels. 
The modular design of the system composed of separate components (modules) that can be connected together. 
The beauty of modular architecture is that you suppose to replace or add any component (module) without affecting the rest of the system. Replaceability (interchangeability) was one of the main reasons behind introducing [Service Layer in Magento 2](https://devdocs.magento.com/guides/v2.2/architecture/archi_perspectives/service_layer.html), as utilizing Service Contracts and providing extension over them, 3rd party developers could enhance out of the box business logic or replace one without breaking the system and other extensions relying on these contracts.

In Magento 2 you will usually see the service contract of a module defined by a set of interfaces in the module’s `/Api` directory, so that Magento module brings both APIs and implementation for these APIs. A module interface expresses the elements (Data/Entity interfaces and Services to manipulate them) that are provided and required by the module. The elements defined in the interface are detectable by other modules, and represent a gateway for communication with the module. The implementation contains the working business logic that corresponds to the elements declared in the interface