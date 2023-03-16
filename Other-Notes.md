# How does jobseeker <-> job matching work?

## Jobseeker Tags

* When a jobseeker creates an account, they enter info on their ideal job.

* This is parsed by a call to the DaVinci API which extracts keywords from the blurb.

![Screenshot 2023-03-16 at 12 26 03 PM](https://user-images.githubusercontent.com/35384393/225731835-6480af03-2e8b-417a-b71f-3ad86d0a5625.png)

## Job Tags

* When an employer creates a job, they enter info on a job's description.

* This is also parsed by a call to the DaVinci API which extracts keywords.

![Screenshot 2023-03-16 at 12 25 53 PM](https://user-images.githubusercontent.com/35384393/225731813-6fb87580-f9ee-450e-9ef2-e9c60b855cea.png)

## Matching

* We then match jobs according to the number of direct matches between a jobseeker's blurb and a job description.

![Screenshot 2023-03-16 at 12 03 21 PM](https://user-images.githubusercontent.com/35384393/225731977-327b7775-b7f6-4db7-b2cd-b38342bcae9a.png)


# How does the DaVinci API call work?

## Sequence Diagram

* The diagram below gives an overview of how the call to the DaVinci API is made.

![Screenshot 2023-03-16 at 12 35 07 PM](https://user-images.githubusercontent.com/35384393/225733486-ee65b242-f4d0-4c13-b01b-7b497052fca4.png)

## Prompt Engineering

* We use prompt engineering to make sure we get valuable results for the user. Here are the prompts we use for the cover letter generator and resume review below.
<img width="718" alt="Screenshot 2023-03-16 at 12 37 25 PM" src="https://user-images.githubusercontent.com/35384393/225733944-b726c7e6-f43c-4918-b60b-c20f36cd7f02.png">

<img width="707" alt="Screenshot 2023-03-16 at 12 37 10 PM" src="https://user-images.githubusercontent.com/35384393/225733896-61fffcf0-bff1-4f54-b651-eebb279b3d3d.png">

* These prompts allow us to display AI-generated, useful output to the user.