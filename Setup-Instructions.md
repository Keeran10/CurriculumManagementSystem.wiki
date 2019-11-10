### Docker

Refer to instructions on wiki page **[Docker Environment](https://github.com/Keeran10/CurriculumManagementSystem/wiki/Docker-Environment)**.

### Local

1. Run MySQL server. Mac OS users can do this through their MySQL installer and Window OS users through `WINDOWS + R` -> `services.msc`. Make sure you are running MySQL Version 5.

2. `git clone <cms-repository>` and import `cms/src/cms-api` inside an IDE such as IntelliJ. Import the maven dependencies, then run `App.java` in `./src/main/java/com.soen490.cms/`. You will now have access to the api at `localhost:8080`.

3. Open a text editor like `VS Code` and import `cms/src/cms-client`. Open the embedded terminal with `ctrl + ~` on Windows and run `npm install` followed by `npm start`. You will now have access to the cms website at `localhost:4200`. 