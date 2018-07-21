#テーブル関係
## User
- Devise使う(オーバーライド)
- name :string

## Tutorial
- title :string
- content :text
- star :integer
- url :string

## Category
- name :string

## Comment
- text

#関連
User - Tutorial : 多 - 多
Tutorial - Category : 多 - 多
Tutorial - Comment : 1 - 多
