Our application is ready for development. We're going to start by creating the React front end. I cut some corners here, as I want to focus more on building a serverless backend rather than making yet another React tutorial.

I am going to keep the instructions on the front end part to a bare minimum. In the end, this tutorial isn't about using Ant Design in React.

Let's open the `pages/index.tsx file`, and paste the following code there:

```jsx
import { Alert, Button, Form, Input, Layout, Typography } from "antd";
import axios, { AxiosError } from "axios";
import Head from "next/head";
import { useState } from "react";
import styles from "../styles/Home.module.css";
import { ClipboardCopy } from "../components/ClipboardCopy";
import About from "../components/About";

const { Header, Content, Footer } = Layout;
const { Title } = Typography;

type ShortenLinkResponse = {
  short_link: string;
};

type ShortenLinkError = {
  error: string;
  error_description: string;
};

type FormValues = {
  link: string;
};

export default function Home() {
  const [status, setStatus] = useState<"initial" | "error" | "success">(
    "initial"
  );
  const [message, setMessage] = useState("");
  const [form] = Form.useForm();

  const onFinish = async ({ link }: FormValues) => {
    try {
      const response = await axios.post<ShortenLinkResponse>(
        "/api/shorten_link",
        { link }
      );
      setStatus("success");
      setMessage(response.data?.short_link);
    } catch (e) {
      const error = e as AxiosError<ShortenLinkError>;
      setStatus("error");
      setMessage(
        error.response?.data?.error_description || "Something went wrong!"
      );
    }
  };

  const onFinishedFailed = () => {
    setStatus("error");
    const error = form.getFieldError("link").join(" ");
    setMessage(error);
  };

  return (
    <Layout>
      <Head>
        <title>8bits Link Shortener</title>
        <link rel="icon" href="/favicon.ico" />
      </Head>
      <Header>
        <nav className={styles.nav}>
          <a href="/">
            <div className={styles.logo} />
            <h1 className={styles.name}>Link Shortener</h1>
          </a>
          <div>
            <About />
          </div>
        </nav>
      </Header>
      <Content className={styles.content}>
        <div className={styles.shortner}>
          <Title level={5}>Paste your lengthy link</Title>
          <Form
            form={form}
            onFinish={onFinish}
            onFinishFailed={onFinishedFailed}
          >
            <div className={styles.linkField}>
              <div className={styles.linkFieldInput}>
                <Form.Item
                  name="link"
                  noStyle
                  rules={[
                    {
                      required: true,
                      message: "Please paste a correct link",
                      type: "url",
                    },
                  ]}
                >
                  <Input
                    placeholder="https://your-long-link.com/blah-blah-blah-blah-blah-blah-blah-blah-blah-blah-blah-blah"
                    size="large"
                  />
                </Form.Item>
              </div>
              <div className={styles.linkFieldButton}>
                <Form.Item>
                  <Button
                    className={styles.submitButton}
                    type="primary"
                    htmlType="submit"
                    style={{ width: "100%" }}
                    size="large"
                  >
                    Shorten!
                  </Button>
                </Form.Item>
              </div>
            </div>
          </Form>
          <Title level={5}>Copy shortened link</Title>
          {["error", "success"].includes(status) && (
            <Alert
              showIcon
              message={message}
              type={status as "error" | "success"}
              action={<ClipboardCopy copyText={message} />}
            />
          )}
        </div>
      </Content>
      <Footer className={styles.footer}>
        <a
          className={styles.link}
          href="https://uiuxarghya.vercel.app"
          target="_blank"
        >
          Arghya Ghosh
        </a>{" "}
        aka{" "}
        <a
          className={styles.link}
          href="https://twitter.com/uiuxarghya"
          target="_blank"
        >
          @uiuxarghya
        </a>{" "}
        | 8bits Link Shortener &copy; 2020 - {new Date().getFullYear()}. All
        rights reserved.
      </Footer>
    </Layout>
  );
}
```
Let's look at what is under the hood of the code. The application has three states:

- `initial` – when the application is loaded, and the user hasn't taken any action yet.
- `success` – when the user has copy-pasted the link, clicked "Shorten", and our system has generated a link for them. The application will render a link -below the form.
- error – if something went wrong, the application will display an error below the form. For example, if the user entered an incorrect link.
We exposed two methods that are responsible for dealing with forms. The first one, `onFinish`, makes a request to our API to generate a link. The second one, `onFinishedFailed`, is responsible for displaying the form validation errors.

We don't need to implement form validation on our own. Ant Design comes with an advanced Form component that handles it for us.

The look and feel of our web app can still be improved, and let's add some styles to it. We need to create a CSS file in the `styles` directory. I'm going to call it `Home.modules.css`. You can create a file on your own in your IDE or by typing this command:

```bash
$ touch styles/Home.module.css
```
Now we need to add some styles:

```css
// @file: https://github.com/mateuszsokola/yals/blob/main/styles/Home.module.css
.logo {
  float: left;
  width: 120px;
  height: 30px;
  margin: 16px 24px 16px 0;
  background: rgba(255,255,255,.3);
}

.content {
  display: flex;
  align-items:  center;
  padding: 0 50px;
  min-height: calc(100vh - 64px - 70px);
}

.shortner {
  width: 100%;
  background: #fff;
  padding: 24px 20px;
}

.linkField {
  display: flex;
  width: 100%;
}

.linkFieldInput {
  flex: 100%;
  margin-right: 5px;
}

.linkFieldButton {
  width: 120px;
}

.footer {
  text-align: center;
}
```
And this is how your web app should look now:

layout
Alright, the view of our application is done. Now we can focus on the business logic behind it.