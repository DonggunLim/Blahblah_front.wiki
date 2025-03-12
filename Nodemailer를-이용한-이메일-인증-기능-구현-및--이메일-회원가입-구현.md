## [이메일 회원가입]
서비스에서는 Google 소셜 회원가입과 이메일 인증 회원가입 두 가지 방식을 제공합니다.
이메일 회원가입의 경우, 인증된 이메일만 가입할 수 있도록 하기 위해 인증 절차를 추가했습니다.

### 인증 절차
1. 사용자가 프론트엔드 폼에서 이메일 입력 후 전송
2. 백엔드에서 Nodemailer를 이용해 해당 이메일로 OTP(임시 비밀번호) 전송
3. 사용자가 이메일에서 OTP를 확인하고 입력하면 인증 완료
4. 이메일 인증이 완료된 경우에만 회원가입 가능

현재 위 흐름으로 구현되어 있습니다.


### 프론트엔드 컴포넌트 작성

프론트엔드에는 이메일과 비밀번호를 받을수 있는 폼 컴포넌트와 이메일에서 수신하는 OTP번호를 인증할수있는 페이지를 만들어 주었습니다.

[EmailAuthFrom.tsx](https://github.com/DonggunLim/Blahblah_front/blob/main/src/components/EmailAuthForm.tsx) 

[EmailOtpPage.tsx](https://github.com/DonggunLim/Blahblah_front/blob/main/src/pages/EmailOtpPage.tsx) 


### 백엔드 Nodemailer 설정
백엔드에서는 Nodemailer를 활용하여 이메일 인증 기능을 구현하였습니다.
이를 위해 이메일을 전송하는 유틸리티 함수를 생성하였습니다.

[nodemailer.util.js](https://github.com/DonggunLim/Blahblah_back/blob/main/src/utils/nodemailer.util.js) 

클라이언트가 /signup/otp API를 호출하면,
입력한 이메일이 데이터베이스에 이미 존재하는지 확인한 후,
해당 이메일로 OTP를 생성하여 전송합니다.

OTP는 crypto 모듈을 활용해 생성하며, 항상 지정된 길이를 유지하도록 padStart()를 적용하였습니다.

```javascript
// index.util.js
const createOtp = (length) => {
  return crypto
    .randomInt(0, Math.pow(10, length)) 0 ~ length 난수 생성
    .toString()
    .padStart(length, "0"); // length 길이 유지
};
```

클라이언트가 /signup/otp/verify API를 호출하면,
백엔드는 쿠키에서 OTP 토큰을 가져와 인증 요청을 검증합니다.
OTP가 일치하면 회원가입을 완료하고,
OTP가 틀리거나 만료되었을 경우 에러 메시지를 반환합니다.

```javascript
authController.post("/signup/otp/verify", async (req, res) => {
  const { otpToken } = req.cookies;
  if (!otpToken) {
    return res
      .status(400)
      .json({ isError: true, message: "쿠키가 만료되었습니다." });
  }

  const { otp } = req.body;
  if (!otp) {
    return res
      .status(400)
      .json({ isError: true, message: "otp 번호가 필요합니다." });
  }

  const { userId } = verifyToken(otpToken);
  try {
    const tempUser = await findTempUserById(userId);
    if (!tempUser) {
      return res
        .status(400)
        .json({ isError: true, message: "유효하지 않은 OTP 요청입니다." });
    }
    if (otp !== tempUser.otp) {
      return res
        .status(400)
        .json({ isError: false, message: "otp 정보가 잘못 되었습니다." });
    }

    await createUser({
      email: tempUser.email,
      password: tempUser.password,
      nickname: tempUser.email.split("@")[0],
    });

    return res
      .status(201)
      .json({ isError: false, message: "회원가입에 성공 하였습니다." });
  } catch (error) {
    console.log(error);
    return res
      .status(500)
      .json({ isError: true, message: "otp 인증에 실패했습니다." });
  }
});
```

### OTP 유효기간 및 자동 삭제 설정

OTP 인증을 진행하는 동안 임시 사용자 정보를 저장할 tempUser 스키마를 생성하였습니다.
이 스키마에는 MongoDB의 TTL(Time-To-Live) 기능을 적용하여, 5분이 지나면 자동으로 삭제되도록 설정하였습니다.

```javascript
// tempUser.schema.js
const tempUserSchema = new mongoose.Schema({
  email: {
    type: String,
    required: true,
    unique: true,
  },
  password: {
    type: String,
  },
  otp: {
    type: String,
    required: true,
  },
  expireAt: {
    type: Date,
    default: Date,
    expires: 300,
  },
});
```