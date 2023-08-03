# Backend

## Badge
```
{
  badge_id: {
    //뱃지 ID(TokenID)
    type: String,
  },
  name: {
    // 뱃지 이름
    type: String,
  },
  description: {
    // 뱃지 설명
    type: String,
  },
  type: {
    // 뱃지 타입
    // 0, 1, 2
    type: Number,
  },
  image_url: {
    // 뱃지 이미지 URL
    type: String,
  },
  token_uri: {
    // 뱃지 토큰 Uri
    type: String,
  }
  ,
  event_id: {
    // 이벤트 ID
    type: String,
  },
  initial_quantity: {
    // 뱃지 초기 발행량
    type: Number,
  },
  remain_quantity: {
    // 뱃지 잔여 발행량
    type: Number,
  },
  owners: [
    // 뱃지 소유자 [address]
    {
      address: {
        type: String,
      },
    },
  ],
  created_at: {
    // 뱃지 생성일
    type: Date,
    default: Date.now,
  },
  updated_at: {
    // 뱃지 수정일
    type: Date,
    default: Date.now,
  },
  event: {
    // events collection의 _id를 참조
    type: mongoose.Schema.Types.ObjectId,
    ref: 'event',
  },
}
```

## Comments
```
{
  user_id: {
    // users collection의 _id를 참조
    type: mongoose.Schema.Types.ObjectId,
    ref: 'user',
  },
  post_id: {
    // posts collection의 _id를 참조
    type: mongoose.Schema.Types.ObjectId,
    ref: 'post',
  },
  content: {
    // 댓글 내용
    type: String,
  },
  likes: {
    // 좋아요
    count: {
      // 좋아요 수
      type: Number,
      default: 0,
    },
    likers: {
      // 좋아요 누른 사용자
      type: Array,
    },
  },
  created_at: {
    // 댓글 생성일
    type: Date,
    default: Date.now,
  },
  updated_at: {
    // 댓글 수정일
    type: Date,
    default: Date.now,
  },
}
```

## DNFTs

```
{
  token_id: {
    // 토큰 ID
    type: Number,
  },
  user_id: {
    // 사용자 ID
    type: String,
  },
  name: {
    //변동 가능
    type: String,
  },
  description: {
    //변동 가능
    type: String,
  },
  token_uri: {
    //변동 가능
    type: String,
  },
  dnft_level: {
    //변동 가능
    type: Number,
  },
  created_at: {
    // DNFT 정보 생성일
    type: Date,
    default: Date.now,
  },
  updated_at: {
    // DNFT 정보 수정일
    type: Date,
    default: Date.now,
  },
  user: {
    // users collection의 _id를 참조
    type: mongoose.Schema.Types.ObjectId,
    ref: 'user',
  },
}
```

## EventEntries

```
{
  event_id: {
    // 이벤트 ID
    type: mongoose.Schema.Types.ObjectId,
    ref: 'event',
  },
  user_id: {
    // 사용자 ID
    type: mongoose.Schema.Types.ObjectId,
    ref: 'user',
  },
  is_confirmed: {
    // 참가 확정 여부
    type: Boolean,
    default: false,
  },
  is_nft_issued: {
    // nft 지급 여부
    type: Boolean,
    default: false,
  },
  is_token_rewarded: {
    // 후기 작성 보상 지급 여부
    type: Boolean,
    default: false,
  },
  created_at: {
    // 이벤트 참가자 데이터 생성일
    type: Date,
    default: Date.now,
  },
  updated_at: {
    // 이벤트 참가자 데이터 수정일
    type: Date,
    default: Date.now,
  },
}
```

## EventHosts
```
{
  name: {
    // 주최측 이름
    type: String,
  },
  email: {
    // 주최측 이메일
    type: String,
  },
  phone_number: {
    // 주최측 전화번호
    type: String,
  },
  wallet_addrss: {
    // 주최측 지갑 주소
    type: String,
  },
  organization: {
    // 주최측 단체명
    type: String,
  },
  created_at: {
    // 호스트 생성일
    type: Date,
    default: Date.now,
  },
  updated_at: {
    // 호스트 정보 수정일
    type: Date,
    default: Date.now,
  },
}
```

## Events

```
{
  title: {
    // 이벤트명
    type: String,
  },
  host_id: {
    // 주최측 ID
    type: mongoose.Schema.Types.ObjectId,
    ref: 'eventHost',
  },
  poster_url: {
    // 포스터 이미지 URL
    type: String,
  },
  content: {
    // 이벤트 내용
    type: String,
  },
  location: {
    // 개최지 (도, 특별시 단위)
    type: String,
  },
  capacity: {
    // 모집 인원
    type: Number,
  },
  remaining: {
    // 남은 인원
    type: Number,
  },
  status: {
    // 이벤트 진행 상태
    type: String,
    enum: ['created', 'recruiting', 'progressing', 'finished', 'canceled'],
  },
  event_type: {
    // 이벤트 타입
    // 선착순(fcfs), 추첨
    type: String,
    enum: ['fcfs', 'random'],
  },
  recruitment_start_at: {
    // 모집 시작일
    type: Date,
  },
  recruitment_end_at: {
    // 모집 마감일
    type: Date,
  },
  event_start_at: {
    // 이벤트 시작일
    type: Date,
  },
  event_end_at: {
    // 이벤트 종료일
    type: Date,
  },
  view: {
    count: {
      // 조회수
      type: Number,
      default: 0,
    },
    viewers: {
      // 조회자
      type: Array,
    },
  },
  created_at: {
    // 이벤트 생성일
    type: Date,
    default: Date.now,
  },
  updated_at: {
    // 이벤트 정보 수정일
    type: Date,
    default: Date.now,
  },
}
```

## Mails
```
{
  email: {
    // 인증 코드를 받은 사용자 이메일
    type: String,
  },
  code: {
    // 인증 코드
    type: String,
  },
  authenticated: {
    // 인증 여부
    type: Boolean,
    default: false,
  },
  expiry: {
    // 인증 코드 만료 시간
    type: Date,
  },
  created_at: {
    // 데이터 생성일
    type: Date,
    default: Date.now,
  },
}
```

## Posts
```
{
  user_id: {
    // users collection의 _id를 참조
    type: mongoose.Schema.Types.ObjectId,
    ref: 'user',
  },
  category: {
    // 게시글 카테고리
    type: String,
    enum: ['notice', 'general', 'review'],
  },
  event_id: {
    // events collection의 _id를 참조
    type: mongoose.Schema.Types.ObjectId,
    ref: 'event',
  },
  title: {
    // 게시글 제목
    type: String,
  },
  content: {
    // 게시글 내용
    type: String,
  },
  media: {
    // 게시글 미디어
    img: {
      // 이미지
      type: Array,
    },
    video: {
      // 비디오
      type: Array,
    },
  },
  view: {
    count: {
      // 조회수
      type: Number,
      default: 0,
    },
    viewers: {
      // 조회자
      type: Array,
    },
  },
  created_at: {
    // 게시글 생성일
    type: Date,
    default: Date.now,
  },
  updated_at: {
    // 게시글 수정일
    type: Date,
    default: Date.now,
  },
}
```

## Users
```
{
  email: {
    // 사용자 이메일
    type: String,
    required: true,
    unique: true,
  },
  name: {
    // 사용자 이름
    type: String,
    required: true,
  },
  phone_number: {
    // 사용자 전화번호
    type: String,
    required: true,
  },
  user_type: {
    // 사용자 권한
    type: String,
    enum: ['user', 'admin'],
  },
  hashed_pw: {
    // 사용자 비밀번호 (해시)
    type: String,
  },
  nickname: {
    // 사용자 닉네임
    type: String,
    unique: true,
  },
  social_provider: {
    // 소셜 로그인
    type: String,
    enum: ['none', 'kakao', 'google'],
  },
  banner_img_url: {
    // 배너 이미지 URL
    type: String,
  },
  wallet: {
    address: {
      // 사용자 지갑 주소
      type: String,
    },
    private_key: {
      // 사용자 지갑 비밀키 (해시)
      type: String,
    },
    token_amount: {
      // 사용자 토큰 수량
      type: Number,
    },
    badge_amount: {
      // 사용자 뱃지 수량
      type: Number,
    },
    total_badge_score: {
      // 사용자 뱃지 총 점수
      type: Number,
    },
  },
  created_at: {
    // 사용자 생성일
    type: Date,
    default: Date.now,
  },
  updated_at: {
    // 사용자 정보 수정일
    type: Date,
    default: Date.now,
  },
}
```

# Daemon

## transaction
```
{
  sender: { type: String, required: true },
  recipient: {type: String},
  name: {type: String},
  description: {type: String},
  account: { type: String },
  badgeType: { type: Number },
  amount: { type: mongoose.Schema.Types.Mixed },
  uri: { type: String },
  data: { type: mongoose.Schema.Types.Mixed, required: true },
  createdAt: { type: Date, default: Date.now },
}
```