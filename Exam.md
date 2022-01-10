Please read the questions carefully and answer them using English!

=======================================================
Question #1 - Rails - Identify the Problem and Refactor
=======================================================

Please identify the problems and tell us what the problems are, then improve this Rails action by coding your own version! If you'd like to put some code in another file such as model, service, or validator, please state so.
```
def authenticate
  user = User.find(params[:username])
  if user.check_password(params[:password])
    render json: user
  else
    render json: { errors: ["wrong username or password"] }, status: :unauthorized
  end
end
```
======
ANSWER
======

The `user = User.find(params[:username])` line, I think, would cause an issue. You'll have to tell the `find` method that you are targeting the `username` field here.

So the new code would look like this.
```
def authenticate
  user = User.find(username: user_params[:username])
  if user.check_password(user_params[:password])
    render json: user
  else
    render json: { errors: ["wrong username or password"] }, status: :unauthorized
  end
end

private

def user_params
  params.permit(:username, :password)
end
```

===============================================
Question #2 - Rails - Refactor and Optimization
===============================================

If a controller action is being used heavily and it has messy queries like below, how would you improve its performance? Please code your own version and explain it to us!

Hints and Tips!

Basically, you only have to return memberships that can be filtered by coach_id and can be searched by student_username.
You can improve it by using eager loading or MongoDB aggregate, but if you have other ways to improve its performance, you can explain it to us.

Using MongoDB aggregate would be a plus point!
```
class MembershipsController < ApplicationController 
  def index
    @memberships = if params[:coach_id].present?
      virtual_room_ids = VirtualRoom
        .where(coach_id: params[:coach_id])
        .pluck(:id)
      Membership.where(virtual_id: virtual_room_ids)
    else
      Membership.all
    end
    
    if params[:student_username].present?
      student_username = Student.arel_table[:username]
      student_ids = Student.where(
          student_username.matches("%#{params[:student_username]}%")
        ).pluck(:id)
      @memberships = @memberships.where(student_id: student_ids)
    end
  end
end

# Models
class VirtualRoom < ApplicationRecord
  belongs_to :coach
  has_many :memberships
end

class Membership < ApplicationRecord
  belongs_to :virtual_room
  belongs_to :student
end

class Student < ApplicationRecord
  has_many :memberships
end

class Coach < ApplicationRecord
  has_many :virtual_rooms
end
```
======
ANSWER
======

By using the defined active_record associations, I think this would be easier to read and optimize.
```
class MembershipsController < ApplicationController 
 def index
  @memberships = Membership.all
  @memberships = if params[:coach_id].present?
   coach = Coach.find(params[:coach_id])
   coach.searchable_memberships
  end
   
  if params[:student_username].present?
   student = Student.find(username: params[:student_username])
   @memberships = @memberships.where(student_id: student.id)
  end
 end
end

# Models
class VirtualRoom < ApplicationRecord
 belongs_to :coach
 has_many :memberships
end

class Membership < ApplicationRecord
 belongs_to :virtual_room
 belongs_to :student
end

class Student < ApplicationRecord
 has_many :memberships
end

class Coach < ApplicationRecord
 has_many :virtual_rooms

 def searchable_memberships
  Memberships.where(virtual_id: virtual_rooms.ids)
 end
end
```

=================================================
Question #3 - Architecture - Data Synchronization
=================================================

Given 2 or more different services, please design a system for all services to maintain up-to-date data without sharing their databases—for example, concrete use case: user & billing services.
Then you have to explain to us how the data flows and how the data sync between databases.
And what stacks that you recommend, and why?

Hints and Tips!

You choose which methodology you use, such as BFF, Hexagonal Architecture, Event-driven Architecture, etc.
You also can draw a simple architecture diagram by using external websites like plantuml, lucid.app, etc. And upload put the image url here with your explanation.

======
ANSWER
======

You can build API interfaces on both the systems to allow the applications to communicate with each other.