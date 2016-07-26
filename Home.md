#Bind parameters

<p>Both named and positional query parameters are supported, the Query API offers several methods to bind arguments. The JPA specification numbers positional parameters from one. Named parameters are identifiers of the form :paramname in the query string. Named parameters should be preferred, they are more robust and easier to read and understand:</p>

`// Named parameter (preferred)`<br>
`Query q = em.createQuery("select cat from DomesticCat cat where cat.name = :name");`<br>
`q.setParameter("name", "Fritz");`<br>
`List cats = q.getResultList();`<br>
<br>
`// Positional parameter`<br>
`Query q = em.createQuery("select cat from DomesticCat cat where cat.name = ?1");`<br>
`q.setParameter(1, "Izi");`<br>
`List cats = q.getResultList();`<br>
<br>
`// Named parameter list`<br>
`List names = new ArrayList();`<br>
`names.add("Izi");`<br>
`names.add("Fritz");`<br>
`Query q = em.createQuery("select cat from DomesticCat cat where cat.name in (:namesList)");`<br>
`q.setParameter("namesList", names);`<br>
`List cats = q.list();`<br>