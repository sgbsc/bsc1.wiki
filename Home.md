# Welcome to the bsc1 wiki!
I hope to plan out the project here because there doesn't seem to be a way to do it using commits and branches in a way I'd like. I'm probably not thinking like git yet, but I'd like to plan out my branch strategy and know at what point I added features.

I'm going to document it by branch name, as these made sense to me at the time and are easy to search for in my blog too. They're also compact additions of functionality to my project. I haven't been able to see how to visualize these once they've been merged, but I'll probably need tags of something.

## initial
Create a basic Spring Boot project

## initialdb
Added JdbcTemplate support for h2 database, data.sql and schema.sql files, Thymeleaf template support to view database entries.

I don't plan to use Thymeleaf, as I want to separate out the front-end entirely, but it's used in my tutorial and its an easy win for the UI. I used https://divtable.com/table-styler/ to create some css for the table. It looks awful, but it is styled. I plan to use Angular 2, and am doing a tutorial on it on Safari Live Lessons.

## JPAandSpringProfiles

Added JPA, and a dev (h2) and test (MySQL) database. I need to research how to build my app in maven to exclude the database starters from the jar that are not applicable.

## Angular

To do. Following a Safari Learning Path on it.

