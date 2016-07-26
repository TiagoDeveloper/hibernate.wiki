#Bind parameters

Both named and positional query parameters are supported, the Query API offers several methods to bind arguments. The JPA specification numbers positional parameters from one. Named parameters are identifiers of the form **:paramname** in the query string. Named parameters should be preferred, they are more robust and easier to read and understand:

```
// Named parameter (preferred)
Query q = em.createQuery("select cat from DomesticCat cat where cat.name = :name");
q.setParameter("name", "Fritz");
List cats = q.getResultList();
```
```
// Positional parameter<br>
Query q = em.createQuery("select cat from DomesticCat cat where cat.name = ?1");
q.setParameter(1, "Izi");
List cats = q.getResultList();
```
```
// Named parameter list
List names = new ArrayList();
names.add("Izi");
names.add("Fritz");
Query q = em.createQuery("select cat from DomesticCat cat where cat.name in (:namesList)");
q.setParameter("namesList", names);
List cats = q.list();
```
> Fonte: https://docs.jboss.org/hibernate/entitymanager/3.6/reference/en/html_single/