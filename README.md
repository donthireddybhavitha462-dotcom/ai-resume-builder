import os

def create_resume():
    print("=" * 60)
    print("           AI RESUME BUILDER")
    print("=" * 60)

    name = input("Full Name: ")
    email = input("Email: ")
    phone = input("Phone Number: ")
    address = input("Address: ")

    print("\n--- Career Objective ---")
    objective = input("Objective: ")

    print("\n--- Education ---")
    education = input("Education: ")

    print("\n--- Skills ---")
    skills = input("Skills (comma separated): ")

    print("\n--- Experience ---")
    experience = input("Work Experience: ")

    print("\n--- Projects ---")
    projects = input("Projects: ")

    print("\n--- Certifications ---")
    certifications = input("Certifications: ")

    print("\n--- Achievements ---")
    achievements = input("Achievements: ")

    resume = f"""
============================================================
                        RESUME
============================================================

Name        : {name}
Email       : {email}
Phone       : {phone}
Address     : {address}

------------------------------------------------------------
CAREER OBJECTIVE
------------------------------------------------------------
{objective}

------------------------------------------------------------
EDUCATION
------------------------------------------------------------
{education}

------------------------------------------------------------
SKILLS
------------------------------------------------------------
{skills}

------------------------------------------------------------
WORK EXPERIENCE
------------------------------------------------------------
{experience}

------------------------------------------------------------
PROJECTS
------------------------------------------------------------
{projects}

------------------------------------------------------------
CERTIFICATIONS
------------------------------------------------------------
{certifications}

------------------------------------------------------------
ACHIEVEMENTS
------------------------------------------------------------
{achievements}

============================================================
"""

    with open("generated_resume.txt", "w", encoding="utf-8") as file:
        file.write(resume)

    print("\nResume generated successfully!")
    print("Saved as: generated_resume.txt")


def main():
    while True:
        print("\n========== AI RESUME BUILDER ==========")
        print("1. Create Resume")
        print("2. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            create_resume()
        elif choice == "2":
            print("Thank you for using AI Resume Builder!")
            break
        else:
            print("Invalid choice!")

if __name__ == "__main__":
    main()
