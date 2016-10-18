```java

// Service
// collekce funcí
// state-less

class UserService {
	
	Collection<User> generateUsers(int limit) {
		collection = [];
		for(int i=1; i < limit; i++) {
			user = new User("Petr Dočasný");
			collection.push(user);
		}
		return collection;
	}
	
}

// Repository
class UserRepository {
	private EntityMangaer em;
	
	public UserRepository(EntityManager em) {
		this.em = em;
	}
	
	public User getById(int id) {
		user = em.createQuery("SELECT User u WHERE u.id = %i", id).fetch();
		return user;
	}
	
	Collection<User> getMostPopularUsers(int limit) {
		// ...
		return ..;
	}
}

// Facade
class UserFacade {
	
	private UserRepository repository;
	
	private EntityManager em;
	
	private PasswordCalculator passwordCalculator;
	
	public changePassword(int id, string newPassword) {
		user = repository.getById(id); // throws exception if not found
		user.changePassword(passwordCalculator, newPassword);
		
		em.persist(user);
		em.flush(); // actually saves the data!
	}
	
}


// Entity
// "thread of continuity" --> unikátní identifikátor
class User
{
	private int id;

	private string name;

	private string passwordHash;

	private Collection<User> inRelation;
	
	public User(string name) {
		this.name = name;
	}

	/**
	 * Change user password
	 */
	public void changePassword(PasswordCalculator calculator, string newPassword) {
		this.passwordHash = calculator.computeHash(newPassword); // business logika
	}

}



class CommandLineApp {
	
	private UserFasade userFacade;
	
	public run() {
		
		int id = readline();
		
		userFacade.changePassword(id);
		
		System.out.printLn("Done.");
	}
	
}



```