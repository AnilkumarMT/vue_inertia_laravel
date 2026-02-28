<script setup>
import { useForm } from '@inertiajs/vue3'

const props = defineProps({ student: Object })

const form = useForm({
    name: props.student.name,
    email: props.student.email,
    phone: props.student.phone,
    course: props.student.course,
    photo: null
})

const submit = () => {
    form
        .transform((data) => ({
            ...data,
            _method: 'put'
        }))
        .post(`/students/${props.student.id}`, {
            forceFormData: true
        })
}
</script>

<template>
    <AuthenticatedLayout>
        <template #header>
            <h2 class="font-semibold text-xl text-gray-800 leading-tight">
                Edit Student
            </h2>
        </template>

        <div class="py-8 px-6">
            <div class="max-w-3xl mx-auto bg-white shadow-xl rounded-2xl p-8">

                <h1 class="text-2xl font-bold text-gray-800 mb-6">
                    Update Student Details
                </h1>

                <form @submit.prevent="submit" class="space-y-6">

                    <!-- Name -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">
                            Name
                        </label>
                        <input
                            v-model="form.name"
                            type="text"
                            class="w-full border-gray-300 rounded-lg shadow-sm focus:ring focus:ring-blue-200 focus:border-blue-400"
                        />
                        <p v-if="form.errors.name" class="text-red-500 text-sm mt-1">
                            {{ form.errors.name }}
                        </p>
                    </div>

                    <!-- Email -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">
                            Email
                        </label>
                        <input
                            v-model="form.email"
                            type="email"
                            class="w-full border-gray-300 rounded-lg shadow-sm focus:ring focus:ring-blue-200 focus:border-blue-400"
                        />
                        <p v-if="form.errors.email" class="text-red-500 text-sm mt-1">
                            {{ form.errors.email }}
                        </p>
                    </div>

                    <!-- Phone -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">
                            Phone
                        </label>
                        <input
                            v-model="form.phone"
                            type="text"
                            class="w-full border-gray-300 rounded-lg shadow-sm focus:ring focus:ring-blue-200 focus:border-blue-400"
                        />
                    </div>

                    <!-- Course -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">
                            Course
                        </label>
                        <input
                            v-model="form.course"
                            type="text"
                            class="w-full border-gray-300 rounded-lg shadow-sm focus:ring focus:ring-blue-200 focus:border-blue-400"
                        />
                        <p v-if="form.errors.course" class="text-red-500 text-sm mt-1">
                            {{ form.errors.course }}
                        </p>
                    </div>

                    <!-- Current Photo -->
                    <div v-if="props.student.photo_url">
                        <label class="block text-sm font-medium text-gray-700 mb-2">
                            Current Photo
                        </label>
                        <img
                            :src="props.student.photo_url"
                            class="w-24 h-24 rounded-full object-cover border shadow"
                        />
                    </div>

                    <!-- Upload New Photo -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-1">
                            Change Photo
                        </label>
                        <input
                            type="file"
                            @change="e => form.photo = e.target.files[0]"
                            class="block w-full text-sm text-gray-600
                                   file:mr-4 file:py-2 file:px-4
                                   file:rounded-lg file:border-0
                                   file:text-sm file:font-semibold
                                   file:bg-blue-50 file:text-blue-700
                                   hover:file:bg-blue-100"
                        />
                        <p v-if="form.errors.photo" class="text-red-500 text-sm mt-1">
                            {{ form.errors.photo }}
                        </p>
                    </div>

                    <!-- Buttons -->
                    <div class="flex justify-end space-x-4">
                        <Link
                            href="/students"
                            class="px-4 py-2 bg-gray-200 text-gray-700 rounded-lg hover:bg-gray-300 transition"
                        >
                            Cancel
                        </Link>

                        <button
                            type="submit"
                            :disabled="form.processing"
                            class="px-6 py-2 bg-green-600 text-white rounded-lg shadow hover:bg-green-700 transition disabled:opacity-50"
                        >
                            <span v-if="form.processing">Updating...</span>
                            <span v-else>Update Student</span>
                        </button>
                    </div>

                </form>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
