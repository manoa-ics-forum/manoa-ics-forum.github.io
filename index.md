---
layout: default
title: Manoa Forums
---

![Hero](assets/images/hero.png)

## **Overview**

Manoa Forums is a web application where students at the University of Hawaii at Manoa can connect, share ideas, and discuss academics, campus life, and experiences across Hawaii. The platform is designed to help students ask questions, exchange advice, and build a stronger campus community through open discussion.

Students often rely on multiple platforms to find information about courses, campus events, academic resources, and student organizations. Manoa Forums addresses this problem by providing a centralized platform where students can ask questions, exchange advice, share resources, and participate in discussions. 

The application allows users to create accounts, publish categorized posts, search for discussions, vote on posts, leave comments and replies, and share image attachments. These features help students communicate and access relevant information more efficiently. 

Our goal is to create an accessible and welcoming online environment that encourages collaboration, strengthens communication, and builds a stronger UH Mānoa community. 

### **Project Links**

- [Manoa Forums GitHub Organization](https://github.com/manoa-ics-forum)
- [Main Repository](https://github.com/manoa-ics-forum/manoa-forums)
- [Documentation Repository](https://github.com/manoa-ics-forum/manoa-ics-forum.github.io)
- [Team Contract](https://docs.google.com/document/d/1pRgygP2X1DNKAQy31okqEMjmKfQE7118Or0AJLBuzIY/edit?usp=sharing)
- [M1 Project Page](https://github.com/orgs/manoa-ics-forum/projects/3/views/1)
- [M2 Project Page](https://github.com/orgs/manoa-ics-forum/projects/4/views/1)
- [M3 Project Page](https://github.com/orgs/manoa-ics-forum/projects/5)

### **Deployment**
- [Vercel Link](https://manoa-forums-r1hv.vercel.app/)

### **The Team**
- [Ethan Batin](https://github.com/ethanbatin)
- [Tyler Gabriel Lasquero](https://github.com/tylergabriellasquero04)
- [Raphael Rios](https://github.com/raffyrivers)
- [Skyler Remata](https://github.com/sremata07)

## **User Guide**

### **Landing Page**

The landing page explains that the forum is a place for people to connect discuss things related  to UH Manoa.

Users can sign in or just view the forums if they want. Viewing forums would NOT require an account, though interacting with posts does.

![Landing Page](assets/images/landingPage.png)
*Landing Pack Mockup by Ethan Batin*

### **Sign In Page**

Ideally, we'd want people to sign in using their UH accounts so people on campus can interact with posts.

If not, we'll pivot to accounts exclusive to the forums page, but for now, the idea is that you sign in through UH.

![Sign In](assets/images/signIn.png)
*Landing Pack Mockup by Ethan Batin*

### **Open Forums Page**

This page is dedicated to showing all the posts which are sorted by most liked / most interacted with.
This page includes features to search for posts with keywords.
Posts show the author, the topic of the post, how many likes a post has, its title, and some of the content, etc.
This page includes a create post button.
This example shows posts made by students, but the school could also use the forums for announcements and such.
A user may vote on a post from this page.

![Open Forums](assets/images/ForumPage.png)
*Landing Pack Mockup by Ethan Batin*

### **Creating Post Page**

This page is dedicated to creating a post before publishing one. Creating a post requires an account.
Users can add image file attachments to their posts.

![Create Post](assets/images/createPost.png)
*Landing Pack Mockup by Ethan Batin*

### **Viewing Post Page**

What viewing a post would look like. Users can also view comments on the post on this page.
Users may reply to other comments and comment on the post from this page. Voting may also be done on this page.

![View Post](assets/images/viewPost.png)
*Landing Pack Mockup by Ethan Batin*

## **Developer Guide** 

To install and run the application perform the following:

**Requirements**
    
 * npm
 * git
 * postgresql

<hr/>

1. **Create a postgres database**
```
createdb forums-db
```
2. **Clone the Repo**

```
git clone https://github.com/manoa-ics-forum/manoa-forums.git
cd manoa-forums
```

3. **Create .env file**

    * Copy the sample.env file and rename it to ```.env```.
    * Change the ```DATABASE_URL``` to match your postgresql setup.

4. **Install Dependencies**
```
npm install
```

5. **Run Database Migrations**
```
npx prisma migrate dev
```

6. **Generate Prisma client**
```
npx prisma generate
```

7. **Seed The Database**
```
npm run seed
```

8. **Start Development Server**
```
npm run dev
```

## **Community Feedback**
Community Member #1: Keldon N. 

Feedback:



Community Member #2: Jalen Y. 

Feedback:

Community Member #3: Justine John C. 

Feedback:

Community Member #4:

Feedback:

Community Member #5: 

Feedback:

