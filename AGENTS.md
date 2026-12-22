## Commands

- Use `bun resume` to generate rendercv resume pdf at ./rendercv_output/Mudit_Somani_CV.pdf
- Use `bun cv` to generate webpage for JSON Resume CV at ./docs/cv.html

## Workflows

### Creating a Resume

1. ask for a job description if not provided one
2. use data from [cv.json](./cv.json) which contains a comprehensive record of my academic and professional history
3. use the _rendercv_ skill to structure [rendercv.yaml](./rendercv.yaml), try not to change the default design
4. use the _resume-bullet-writer_ skill to tailor the points for the selected entries
5. run `bun resume` to generate the pdf
