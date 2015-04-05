# EF Code First project setup

## Install Entity Framework 6

From the **Tools** menu click **NuGet Package Manager** and then click **Package Manager Console**.
In the **Package Manager Console** window enter the following command:

`Install-Package EntityFramework`


## Create the Data Model
In the Models folder, create a class file named Student.cs and replace the template code with the following code:

	namespace ContosoUniversity.Models
	{
		public class Student
		{
			public int ID { get; set; }
			public string LastName { get; set; }
			public string FirstMidName { get; set; }
			public DateTime EnrollmentDate { get; set; }
			
			public virtual ICollection<Enrollment> Enrollments { get; set; }
		}
		
		public enum Grade
		{
			A, B, C, D, F
		}

		public class Enrollment
		{
			public int EnrollmentID { get; set; }
			public int CourseID { get; set; }
			public int StudentID { get; set; }
			public Grade? Grade { get; set; }
			
			public virtual Course Course { get; set; }
			public virtual Student Student { get; set; }
		}
		
		public class Course
		{
			[DatabaseGenerated(DatabaseGeneratedOption.None)]
			public int CourseID { get; set; }
			public string Title { get; set; }
			public int Credits { get; set; }
			
			public virtual ICollection<Enrollment> Enrollments { get; set; }
		}
	}

## Create the Database Context

	namespace ContosoUniversity.DAL
	{
		public class SchoolContext : DbContext
		{
		
			public SchoolContext() : base("SchoolContext")
			{
			}
			
			public DbSet<Student> Students { get; set; }
			public DbSet<Enrollment> Enrollments { get; set; }
			public DbSet<Course> Courses { get; set; }

			protected override void OnModelCreating(DbModelBuilder modelBuilder)
			{
				modelBuilder.Conventions.Remove<PluralizingTableNameConvention>();
			}
		}
	}

## Set up EF to initialize the database with test data