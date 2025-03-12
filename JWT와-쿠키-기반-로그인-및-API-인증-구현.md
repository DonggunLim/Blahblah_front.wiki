## [JWT, 쿠기 이용]
현재 로그인 과정에서 JWT와 쿠키를 활용한 인증 방식을 사용하고 있습니다.
아래 코드는 OAuth 2.0을 통해 사용자를 인증한 후, JWT를 생성하여 쿠키에 저장하는 과정입니다.
쿠키의 만료 시간은 1시간으로 설정했으며, XSS 공격 방지를 위해 httpOnly 속성을 적용하여 JavaScript에서 직접 접근할 수 없도록 했습니다.

```javascript
   const token = createToken({ email, userId: user._id });
   res.cookie("token", token, {
      maxAge: 60 * 1000 * 1000,
      httpOnly: true,
      path: "/",
   });
```

토큰 생성 및 검증 로직은 별도의 유틸 함수로 분리하여 재사용성을 높였습니다.
```javascript
const createToken = ({ email, userId, expires = 1000 * 60 * 60 }) => {
  return jwt.sign({ email, userId }, config.jwt.secretKey, {
    expiresIn: expires,
  });
};

const verifyToken = (token) => {
  return jwt.verify(token, config.jwt.secretKey);
};

module.exports = {
  createToken,
  verifyToken,
};
```

## [API 요청 인증]
백엔드 서버로 들어오는 API 요청은 로그인한 사용자만 접근 가능하도록 JWT를 이용해 인증합니다.
클라이언트가 요청을 보낼 때, 쿠키에서 JWT를 추출하여 유효성을 검증한 후,
DB에서 사용자 정보를 조회하여 확인하는 과정을 거친 후, 다음 단계로 넘깁니다.

이 과정을 미들웨어 withAuth로 구현하였으며, API 요청 시 JWT 만료, 유효성 검사, 사용자 정보 검증 등을 처리합니다.
```javascript
const withAuth = async (req, res, next) => {
  const { token } = req.cookies;
  if (!token) {
    return res
      .status(401)
      .json({ isError: true, message: "토큰이 필요합니다." });
  }
  try {
    const { userId, email } = verifyToken(token);
    const user = await findUserByEmail(email);
    if (!user) {
      return res
        .status(404)
        .json({ isError: true, message: "잘못된 정보 요청 입니다." });
    }
    req.userId = userId;
    req.email = email;
    req.role = user.role;
    next();
  } catch (error) {
    console.log(error);
    const { name } = error;
    if (name === "TokenExpiredError") {
      return res
        .status(401)
        .json({ isError: true, message: "토큰이 만료되었습니다." });
    }

    if (name === "JsonWebTokenError") {
      return res
        .status(401)
        .json({ isError: true, message: "토큰이 올바르지 않습니다." });
    }

    return res
      .status(500)
      .json({ isError: false, message: "토큰을 가져오지 못했습니다." });
  }
};
```
