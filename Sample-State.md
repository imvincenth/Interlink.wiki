```
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "yoonsunah@email.com",
                firstName: "Sunah",
                lastName: "Yoon",
                headline: "Head Marketer at O3",
                countryRegion: "South Korea",
                postalCode: null,
                cityDistrict: "Seoul"
            },
            2: {
                id: 2,
                email: "parkjaewon@email.com",
                firstName: "Jaewon",
                lastName: "Park",
                headline: "Team Manager",
                countryRegion: "South Korea",
                postalCode: null,
                cityDistrict: "Seoul"
            },
            3: {
                id: 3,
                email: "kanggun@email.com",
                firstName: "Gun",
                lastName: "Kang",
                headline: "Rockstar",
                countryRegion: "South Korea",
                postalCode: null,
                cityDistrict: "Seoul"
            }
        },
        posts: {
            1: {
                id: 1,
                userId: 1,
                body: "Welcome to Interlink, a LinkedIn clone!"
            },
            2: {
                id: 2,
                userId: 2,
                body: "Looking for new opportunities."
            }
            3: {
              id: 3,
              userId: 3,
              body: "How should I explain a 2 year work gap?"
            }
        },
        comments: {
            1: {
                id: 1,
                userId: 1,
                commentId: null,
                postId: 1,
                body: "Good luck with your search!!"
            },
            2: {
                id: 2,
                userId: 3,
                commentId: 1,
                postId: null,
                body: "How has your search been?"
            },
        },
        reactions: {
            1: {
                id: 1,
                reactorId: 2,
                commentId: 1,
                postId: null,
                reactType: "curious"
            }
        },
        connections: {
            1: {
                id: 1,
                connectorId: 2,
                connecteeId: 1,
                status: "rejected"
            }
        },
        education: {
            1: {
                id: 1,
                school: "Seoul National University",
                degree: "Bachelor's",
                subject: "Marketing",
                startDate: "2014",
                endDate: "2018",
                grade: null,
                extracurriculars: "Captain of Football Team",
                description: null
            },
            2: {
                id: 2,
                school: "Korea University",
                degree: "Bachelor's",
                subject: "Architecture",
                startDate: "2014",
                endDate: "2019",
                grade: "GPA 4.0",
                extracurriculars: null,
                description: "I love surfing and taking film photos."
            }
            3: {
                id: 3,
                school: "School of Rock",
                degree: "GED",
                subject: "Rock",
                startDate: "2021",
                endDate: "2024",
                grade: null,
                extracurriculars: "Rockstar",
                description: "I'm a rockstar Javscript engineer."
            }
        },
        experiences: {
            1: {
                id: 1,
                userId: 1,
                title: "Marketing Consultant",
                employment_type: "Contractor",
                company: "O3",
                location: "Seoul",
                startDate: "2020",
                currentRole: "Freelancer",
                endDate: "2021",
                industry: "Business",
                headline: "Marketing Consultant at O3",
                description: null
            },
            2: {
                id: 2,
                userId: 2,
                title: "Team Manager",
                employment_type: "Full-time",
                company: "Lego",
                location: "Seoul",
                startDate: "2019",
                currentRole: "Team Manager",
                endDate: "2021",
                industry: "Architecture",
                headline: null,
                description: null
            }
        },
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        session: ["Please enter your password"],
        user: ["User with the given ID does not exist"],
    },
    session: {
        currentUserId: 1
    }
}
