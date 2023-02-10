# ERD

# 하영 - member, admin, blacklist
# 주은 - buy, sell
# 영현 - event, draw
# 재혁 - address, card, point
# 윤영 - wish, conclusion
# 주연 - board, follow, lk, reply, tag

create table board(
	idx int auto_increment primary key,
    content varchar(255),
    img varchar(255),
    hashtag varchar(255)
);

create table follow(
	idx int auto_increment primary key,
    followerIdx int,
    followingIdx int
);

create table lk(
	idx int auto_increment primary key,
    member_idx int,
    board_idx int,
    foreign key(member_idx) references member(idx) on update cascade on delete cascade,
    foreign key(board_idx) references board(idx) on update cascade on delete cascade
);

create table reply(
	idx int auto_increment primary key,
    content varchar(255),
    created_at datetime,
    board_idx int,
    foreign key(board_idx) references board(idx) on update cascade on delete cascade
);

create table tag(
	idx int auto_increment primary key,
    board_idx int,
    product_idx int,
    foreign key(board_idx) references board(idx) on update casc

ade on delete cascade,
    foreign key(product_idx) references product(idx) on update cascade on delete cascade
);
![SHOEKREAM_ERD](https://user-images.githubusercontent.com/61074722/217996965-acdc5922-661d-4eaf-b682-053d3b31865a.png)
# 동일 - penalty, product