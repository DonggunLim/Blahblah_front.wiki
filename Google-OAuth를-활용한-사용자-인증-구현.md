## [Google Oauth2.0 활용]
Google Oauth 2.0을 활용하여 사용자의 소셜 로그인 기능을 구현하였습니다.

사용자는 "구글 계정으로 로그인하기" 버튼을 클릭하면, 백엔드를 거쳐 Google 로그인 페이지로 리다이렉트 됩니다.

```javascript
// signin.tsx 
<GoogleOauthButton
  onClick={() => (window.location.href = "api/auth/google-entry-url")}
>
  구글 계정으로 로그인하기
</GoogleOauthButton>

```

```javascript
// auth.controller.js
authController.get("/google-entry-url", (_req, res) => {
  res.redirect(config.google.oauthEntryUrl);
});
```

이후, 사용자가 인증을 완료한뒤 oauthEntryUrl에 함꼐 제공한 redirectUrl로 요청이 전달되며 이때 함꼐 authorization code를 받아옵니다.
받아온 code로 구글에 request token을 요청하고 이걸 이용하여 사용자의 정보를 가져왔습니다. 이후 받아온 데이터를 DB정보와 비교하여 존재하는 유저일 경우에는 로그인 처리르 해주었고 존재하않는 유저라면 회원가입 처리를 해주었습니다.

```javascript
authController.get("/google-oauth-redirect", async (req, res) => {
  const { code } = req.query;
  try {
    const url = `https://oauth2.googleapis.com/token`;
    const requestToken = await axios.post(url, {
      code,
      client_id: config.google.clientId,
      client_secret: config.google.clientSecret,
      redirect_uri: config.google.redirectUrl,
      grant_type: "authorization_code",
    });
    const { access_token } = requestToken.data;
    const request = await axios.get(
      "https://www.googleapis.com/oauth2/v2/userinfo",
      {
        headers: {
          Authorization: `Bearer ${access_token}`,
        },
      }
    );
    if (request.data) {
      const { email, picture: image } = request.data;
      let user = await findUserByEmail(email);

      if (!user) {
        const nickname = email.split("@")[0];
        user = await createUser({ email, nickname, image });
      } else {
        if (user.deletedAt !== null) {
          return res.redirect(
            `${config.app.frontEndPoint}/signin?errorMessage=이미탈퇴한사용자입니다.`
          );
        }
      }

      const token = createToken({ email, userId: user._id });
      res.cookie("token", token, {
        maxAge: 60 * 1000 * 1000,
        httpOnly: true,
        path: "/",
      });
      res.redirect(config.app.frontEndPoint);
    }
  } catch (error) {
    console.log(error);
    return res
      .status(500)
      .json({ isError: true, message: "구글 계정 연결에 실패했습니다." });
  }
});
```
## [만났던 이슈]

### Redirect URL mismatch
Google OAuth 2.0 인증 과정에서 Redirect URL mismatch 오류가 발생했습니다.
이는 GCP(Google Cloud Platform)에서 OAuth 클라이언트의 승인된 리디렉트 URI(redirect URI) 를 올바르게 설정하지 않아서 발생한 문제였습니다.

초기에 문제를 파악할 때는 VM 환경 변수(env 설정) 적용 오류라고 생각하여 시간을 낭비했습니다.
하지만 처음부터 OAuth 인증 흐름을 다시 점검하면서 원인을 찾았고, 배포 환경에서 Redirect URL을 GCP 콘솔에 등록하지 않은 것이 문제였음을 발견했습니다.


### 현재 흐름에서 프론트엔드에게 정보를 어떻게 전달 할것이지
현재 Google OAuth를 이용한 인증 흐름에서는 인증이 완료되면 백엔드에서 프론트엔드로 리디렉트하는 방식으로 동작합니다.
그러나 **res.redirect()의 Content-Type이 text/html**이므로, JSON을 통해 인증된 사용자 정보를 직접 전달할 수 없는 문제가 있었습니다. 

인증 정보(JWT)는 쿠키에 저장하여 헤더에 포함시켰지만, 프론트엔드에서 로그인한 사용자 정보를 즉시 활용할 수 있도록 별도의 데이터 전달 방식이 필요했습니다.
처음에는 프론트엔드에서 직접 Google로부터 authorization code를 받아 백엔드로 전달하는 방식을 검토했습니다.
그러나 이 방법은 Google OAuth 클라이언트 ID 및 보안 키가 프론트엔드 .env 파일에 노출될 위험이 있어 제외했습니다.

Google OAuth 인증 흐름을 그대로 유지하면서, 사용자 정보를 요청하는 별도의 API 엔드포인트를 추가했습니다.
로그인이 완료되면 프론트엔드는 해당 API를 호출하여 사용자 정보를 가져오고, 이후 코드 메모리 상에서만 저장하여 사용하는 방식으로 구현했습니다.




