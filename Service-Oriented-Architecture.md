# Service-Oriented Architecture (SOA)

Service-Oriented Architecture is an approach where an application is built as a collection of loosely coupled, reusable, and interoperable services.  
Each service performs a specific business function and communicates with other services over a network.

SOA focuses on dividing large systems into independent services that can be built, deployed, maintained, and scaled separately.

---

# Some SOA services are:

- Self-contained  
- Loosely coupled  
- Reusable  
- Discoverable  
- Platform-independent  

---

# Characteristics of SOA

1. Loose Coupling  
   - Services are independent and do not rely on internal details of other services.

2. Reusability 
   - Services are modular and can be reused across applications.

3. Interoperability  
   - Services communicate using standard protocols (e.g., HTTP, XML, JSON, SOAP).

4. Discoverability  
   - Services can be published and located via a service registry.

5. Composability  
   - Multiple services can be combined to build larger workflows.

6. Autonomy  
   - Services control their own logic and data.

7. Statelessness  
   - Most SOA services avoid storing user-specific state internally.

---

# SOA vs Traditional Monolithic Architecture

| Feature | SOA | Monolithic |
|--------|-----|-------------|
| Structure | Many small services | One large application |
| Coupling | Loose | Tight |
| Scalability | Scale each service independently | Must scale entire system |
| Deployment | Deploy services individually | Must redeploy entire system |
| Failure | Other services remain running | One failure may crash everything |

---

